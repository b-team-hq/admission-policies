# PSA-restricted pod mutation via MutatingAdmissionPolicy

Auto-harden pods so they pass the Pod Security Admission **restricted**
profile, using a native Kubernetes `MutatingAdmissionPolicy` — no webhooks,
no admission-controller deployment, just two small YAML objects.

Every pod created in scope gets the following added **per container**
(`containers` and `initContainers`) and at the pod level, **only when the
field is absent** (user-set values are never overwritten):

1. `securityContext.allowPrivilegeEscalation: false`
2. `securityContext.capabilities.drop: ["ALL"]`
3. `securityContext.runAsNonRoot: true`
4. `securityContext.runAsUser: 1000` *(or the namespace annotation below)*
5. `securityContext.seccompProfile.type: RuntimeDefault`
6. `spec.securityContext.fsGroup: 1000` *(pod level, same ID as `runAsUser`)*

Additional behavior:

- **Namespace user-ID override** — annotate a namespace with
  `default/runAsUser: "<integer>"` to use a different ID for both
  `runAsUser` and `fsGroup` (default: `1000`).
- **Opt-in group settings** — `runAsGroup` (per container) and
  `supplementalGroups` (pod level) are injected **only** when the matching
  namespace annotation exists; nothing is set by default:
  - `default/runAsGroup: "<integer>"`
  - `default/supplementalGroups: "<int>[,<int>...]"` (comma-separated)
- **Windows pods are skipped** (`spec.os.name: windows` — seccomp/runAsUser
  hardening doesn't apply there).
- **CREATE only** — securityContexts are immutable after admission anyway.

## Requirements

| | |
|---|---|
| Kubernetes | **>= 1.33** (two-variable CEL comprehensions; MAP `v1` GA needs **1.36**) |
| VKS | **3.7+** (VKS 3.7 = k8s 1.36, VKS 3.8 = k8s 1.37) |
| Not supported | VKS 3.5 / 3.6 (k8s 1.34 / 1.35): the `MutatingAdmissionPolicy` gate is beta, default **off**, and VKS does not expose kube-apiserver feature-gate customization for workload clusters |

Check your version first:

```bash
kubectl version -o json | jq .kubernetesVersion   # or: kubectl get --raw /version
```

On 1.34/1.35 the `v1beta1` API requires a feature gate you likely cannot
enable — upgrade the cluster or use a webhook-based mutator instead.

## Namespace user ID

Default ID is `1000`. To use another one for a namespace (applies to both
`runAsUser` per container and `fsGroup` at pod level):

```bash
kubectl annotate ns my-app default/runAsUser=3000
```

The value must be an integer; pods created **before** the annotation keep
their old values (CREATE-only).

`runAsGroup` and `supplementalGroups` follow the same pattern but are
**not set by default** — they are only injected when the namespace has the
annotation:

```bash
kubectl annotate ns my-app default/runAsGroup=2000
kubectl annotate ns my-app default/supplementalGroups=3000,4000
```

`supplementalGroups` is a comma-separated list of integers (whitespace is
ignored) and lands at pod level in `spec.securityContext.supplementalGroups`;
`runAsGroup` is added per container like `runAsUser`.

## Namespace scope

The policy skips:

- Namespaces matching the glob list in the `skip-excluded-namespaces`
  matchCondition — by default `kube-*`, `gatekeeper-*`, `vmware-system-*`
  and `tkg-*` (covers `kube-system`, `kube-public`, `kube-node-lease`,
  `vmware-system-vksm`, `vmware-system-antrea`, `vmware-system-csi`,
  `vmware-system-cloud-provider`, `tkg-system`, ...). Edit the regex to
  fit your cluster.
- Any namespace labeled `pod-security.kubernetes.io/enforce` of `baseline`
  or `privileged` (a `NotIn` selector also matches namespaces without the
  label).
- Windows pods (`spec.os.name: windows`).

## How it works

One `patchType: JSONPatch` mutation builds the entire patch list in CEL, so
a pod is either **fully hardened or not touched at all** (all-or-nothing;
a failed `add` aborts the whole patch). Computed values live in
`spec.variables`:

- `initContainers` — `object.spec.?initContainers.orValue([])`
- `allContainers` — containers + initContainers
- `runAsUserID` — namespace annotation `default/runAsUser` if
  present, else `1000`
- `runAsGroupID` / `supplementalGroups` — parsed from the
  `default/runAsGroup` / `default/supplementalGroups` annotations; empty/
  `-1` sentinel when absent, so no ops are emitted
- `paths` — per-container `/spec/containers/<i>/securityContext` and
  `/spec/initContainers/<i>/securityContext` paths via the standard
  two-variable comprehension `transformList` (Kubernetes CEL, 1.33+)

Each `add` op is emitted only when the target field is missing (`!has(...)`
filters), so user-set values are never overwritten — e.g. a container with
`runAsUser: 2000` keeps it. Parent objects (`securityContext`,
`capabilities`) are ensured before children are added, because RFC 6902
`add` does not create intermediate objects.

`capabilities.drop` must be a JSONPatch anyway: it is an **atomic list**
(`listType=atomic`) and the API server statically rejects any
`ApplyConfiguration` that touches atomic fields ("may not mutate atomic
arrays, maps or structs").

`failurePolicy: Fail` + `reinvocationPolicy: IfNeeded`: if a CEL expression
ever errors, pod creation is rejected rather than silently admitted
unmutated. Use `Ignore` for a softer rollout.

MAP mutations run **before** PSA validation, so injected pods pass
`restricted`, while user-set-but-invalid values (e.g. `runAsNonRoot: false`)
are still rejected by PSA.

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
   `runAsNonRoot: true`, `runAsUser: 1000`, `seccompProfile.type: RuntimeDefault`,
   plus pod-level `fsGroup: 1000`.

   Also verify a pod that already sets `runAsUser: 2000` keeps it, and that a
   namespace labeled `pod-security.kubernetes.io/enforce: baseline` is untouched.

3. Check policy health:

   ```bash
   kubectl get mutatingadmissionpolicy psa-restricted-mutations -o jsonpath='{.status}' | jq
   ```

## Verified on VKS (k8s v1.36.6+vmware.2)

| Case | Result |
|---|---|
| Bare pod | all 5 container fields + pod `fsGroup` injected |
| User sets `runAsUser: 2000` | 2000 kept, other fields injected |
| User sets `fsGroup: 5000` | 5000 kept |
| User sets `capabilities: {}` | `drop: ["ALL"]` added, other capabilities untouched |
| User sets `drop: ["NET_RAW", "ALL"]` | untouched |
| User sets `runAsNonRoot: false` | not overwritten; PSA rejects (by design) |
| Pod with `initContainers` | init + regular containers both hardened |
| Namespace annotated `default/runAsUser: 3000` | `runAsUser: 3000` + `fsGroup: 3000` everywhere |
| No group annotations | no `runAsGroup` / `supplementalGroups` injected |
| Namespace annotated `default/runAsGroup: 2000` + `default/supplementalGroups: 3000, 4000` | `runAsGroup: 2000` per container, pod `supplementalGroups: [3000, 4000]` |
| User sets own `runAsGroup` / `supplementalGroups` | kept, not overwritten |
| Two containers, second with partial `securityContext` | both mutated at correct indices |
| Windows pod (`spec.os.name: windows`) | skipped entirely |
| Namespace `kube-system` (glob exclusion) | skipped entirely |
| Namespace labeled `pod-security.kubernetes.io/enforce: baseline` | untouched |
| Real (non-dry-run) pod create | persisted with all fields |

Note: VKS enforces PSA `restricted` by default on unlabeled namespaces
(opt-outs are the `baseline`/`privileged` labels) — which is exactly what
this policy exists to satisfy.

## Comparison with a webhook mutator (e.g. Gatekeeper `Assign`)

If you currently mutate pods with OPA Gatekeeper (or any webhook-based
mutator), the behavior maps 1:1:

- Gatekeeper `pathTests: MustNotExist` → the CEL `!has(...)` filters here
- Gatekeeper `match` (kinds/namespaces) → `matchConstraints` +
  `namespaceSelector` + matchConditions here
- Both are idempotent "add if absent", so they can coexist during a cutover
  and converge on the same result.

Differences: no webhook deployment or certificates to run; mutations are
statically validated at policy-apply time (CEL type checking, atomic-field
rules); but CEL expressions are harder to debug than Rego, and Gatekeeper's
`constraintParameters`/Rego-configurable IDs have no direct equivalent here
(the namespace annotation is the built-in knob).

## Rollback

```bash
kubectl delete -f mutating-admission-policy-psa-restricted.yaml
```