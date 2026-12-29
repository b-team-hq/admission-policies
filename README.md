# PSA-restricted pod mutation via MutatingAdmissionPolicy

Auto-harden pods so they pass the Pod Security Admission **restricted**
profile, using a native Kubernetes `MutatingAdmissionPolicy` — no webhooks,
no admission-controller deployment, just two small YAML objects.

Every pod created in scope gets the following added per container, **only
when the field is absent** (user-set values are never overwritten):

1. `securityContext.allowPrivilegeEscalation: false`
2. `securityContext.capabilities.drop: ["ALL"]`
3. `securityContext.runAsNonRoot: true`
4. `securityContext.runAsUser: 1000`
5. `securityContext.seccompProfile.type: RuntimeDefault`

## Requirements

| | |
|---|---|
| Kubernetes | **>= 1.36** (MAP `v1` is GA and enabled by default) |
| VKS | **3.7+** (VKS 3.7 = k8s 1.36, VKS 3.8 = k8s 1.37) |
| Not supported | VKS 3.5 / 3.6 (k8s 1.34 / 1.35): the `MutatingAdmissionPolicy` gate is beta, default **off**, and VKS does not expose kube-apiserver feature-gate customization for workload clusters |

Check your version first:

```bash
kubectl version -o json | jq .kubernetesVersion   # or: kubectl get --raw /version
```

On 1.34/1.35 the `v1beta1` API requires a feature gate you likely cannot
enable — upgrade the cluster or use a webhook-based mutator instead.

## Namespace scope

The policy skips:

- `kube-system`, `kube-public`, `kube-node-lease`, `gatekeeper-system`,
  `vmware-system-vksm`, `vmware-system-antrea`, `vmware-system-csi`,
  `vmware-system-cloud-provider`, `tkg-system` (via the automatic
  `kubernetes.io/metadata.name` label)
- Any namespace labeled `pod-security.kubernetes.io/enforce` of `baseline`
  or `privileged` (a `NotIn` selector also matches namespaces without the
  label)

Adjust the `namespaceSelector` in the manifest to fit your cluster.

## How it works

Mutations 1–4 (`allowPrivilegeEscalation`, `runAsNonRoot`, `runAsUser`,
`seccompProfile`) are `ApplyConfiguration` patches that filter containers
missing the field and patch only those; patches merge field-by-field
(server-side-apply semantics), so user-set values are never overwritten —
e.g. a container with `runAsUser: 2000` keeps it.

`capabilities.drop` is different: it is an **atomic list** (`listType=atomic`),
and the API server statically rejects any `ApplyConfiguration` that touches
atomic fields ("may not mutate atomic arrays, maps or structs"). The drop
mutation therefore uses `patchType: JSONPatch`, which is applied raw with no
atomic check. It builds RFC 6902 patch paths per container using the standard
Kubernetes CEL function `list.indexOf` (from the `kubernetes.lists` CEL
library), and has two branches so every `add` targets an already-existing
parent object (RFC 6902 does not create intermediate objects):

- container without `capabilities` → `add` the whole `capabilities` object
  `{drop: ["ALL"]}` (the parent `securityContext` is guaranteed to exist by
  mutations 1–4, which run first)
- container with `capabilities` but no `drop` → `add` only `drop`, preserving
  user-set `capabilities.add` etc.

Mutations are applied sequentially in list order, and
`reinvocationPolicy: IfNeeded` keeps the result stable under reinvocation.

## Notes

- **Scope is `spec.containers` only.** PSA `restricted` also checks
  `initContainers`, so if you want full compliance, extend the expressions
  (same pattern on `object.spec.initContainers`).
- `failurePolicy: Fail` — if a CEL expression ever errors, Pod creation is
  rejected rather than silently admitted unmutated. Use `Ignore` for a
  softer rollout.
- `UPDATE` is included; pod securityContext is immutable in practice, so
  this is CREATE-dominated.
- MAP mutations run **before** PSA validation, so injected pods pass
  `restricted`, while user-set-but-invalid values (e.g.
  `runAsNonRoot: false`) are still rejected by PSA.

## Install

1. Apply in the workload cluster:

   ```bash
   kubectl apply -f mutating-admission-policy-psa-restricted.yaml
   ```

2. Verify on a test namespace (no PSA labels needed):

   ```bash
   kubectl create ns map-test
   kubectl -n map-test run nginx --image=nginx --dry-run=server -o yaml | grep -A8 securityContext
   ```

   Expect `allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`,
   `runAsNonRoot: true`, `runAsUser: 1000`, `seccompProfile.type: RuntimeDefault`.

   Also verify a pod that already sets `runAsUser: 2000` keeps it, and that a
   namespace labeled `pod-security.kubernetes.io/enforce: baseline` is untouched.

3. Check policy health:

   ```bash
   kubectl get mutatingadmissionpolicy psa-restricted-mutations -o jsonpath='{.status}' | jq
   ```

## Verified on VKS (k8s v1.36.6+vmware.2)

| Case | Result |
|---|---|
| Bare pod | all 5 fields injected |
| User sets `runAsUser: 2000` | 2000 kept, other 4 fields injected |
| User sets `capabilities: {}` | `drop: ["ALL"]` added |
| User sets `drop: ["NET_RAW", "ALL"]` | untouched |
| Two containers, second with partial `securityContext` | both mutated at correct indices |
| Real (non-dry-run) pod create | persisted with all 5 fields |
| Namespace labeled `pod-security.kubernetes.io/enforce: baseline` | untouched, user values intact |

Note: VKS enforces PSA `restricted` by default on unlabeled namespaces
(opt-outs are the `baseline`/`privileged` labels) — which is exactly what
this policy exists to satisfy.

## Comparison with a webhook mutator (e.g. Gatekeeper `Assign`)

If you currently mutate pods with OPA Gatekeeper (or any webhook-based
mutator), the behavior maps 1:1:

- Gatekeeper `pathTests: MustNotExist` → the CEL `!has(...)` filters here
- Gatekeeper `match` (kinds/namespaces) → `matchConstraints` +
  `namespaceSelector` here
- Both are idempotent "add if absent", so they can coexist during a cutover
  and converge on the same result.

Differences: no webhook deployment or certificates to run; mutations are
statically validated at policy-apply time (CEL type checking, atomic-field
rules); but CEL expressions are harder to debug than Rego, and `Assign`
parameterization via `constraintParameters` has no direct equivalent here
(bake defaults into the expressions or use `paramKind`).

## Rollback

```bash
kubectl delete -f mutating-admission-policy-psa-restricted.yaml
```