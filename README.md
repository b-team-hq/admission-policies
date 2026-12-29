# Native MutatingAdmissionPolicy replacement for the Gatekeeper PSA-restricted mutations

Drop-in replacement for [`gatekeeper-psa-restricted-mutations.yaml`](https://github.com/b-team-hq/gatekeeper-policies)
using native Kubernetes `MutatingAdmissionPolicy` (no Gatekeeper required).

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

If you are on 1.34/1.35, stay on Gatekeeper (or upgrade VKS) — the `v1beta1`
API there requires a feature gate you likely cannot enable on VKS.

## What it replicates

All 5 Gatekeeper `Assign` mutations, per container, only when the field is
absent (`MustNotExist`):

1. `securityContext.allowPrivilegeEscalation: false`
2. `securityContext.capabilities.drop: ["ALL"]`
3. `securityContext.runAsNonRoot: true`
4. `securityContext.runAsUser: 1000`
5. `securityContext.seccompProfile.type: RuntimeDefault`

Namespace scope (identical to the Gatekeeper `match` block):

- Excluded: `kube-system`, `kube-public`, `kube-node-lease`, `gatekeeper-system`,
  `vmware-system-vksm`, `vmware-system-antrea`, `vmware-system-csi`,
  `vmware-system-cloud-provider`, `tkg-system` (via the automatic
  `kubernetes.io/metadata.name` label)
- Skipped when `pod-security.kubernetes.io/enforce` is `baseline` or `privileged`
  (label selector `NotIn` also matches namespaces without the label, same as Gatekeeper)

Mechanics: mutations 1–4 (`allowPrivilegeEscalation`, `runAsNonRoot`,
`runAsUser`, `seccompProfile`) are `ApplyConfiguration` patches that filter
containers missing the field and patch only those; patches merge
field-by-field (server-side-apply semantics), so user-set values are never
overwritten — e.g. a container with `runAsUser: 2000` keeps it.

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

## Deliberate differences / notes

- **Scope is `spec.containers` only** — same as the Gatekeeper policies (they do
  not touch `initContainers`). PSA `restricted` also checks initContainers, so
  if you want full compliance you may want to extend the expressions (same
  pattern on `object.spec.initContainers`).
- `failurePolicy: Fail` — if a CEL expression ever errors, Pod creation is
  rejected rather than silently admitted unmutated. Use `Ignore` for a softer
  rollout if preferred.
- `UPDATE` is included to match Gatekeeper (which mutates on create/update);
  pod securityContext is immutable in practice, so this is CREATE-dominated.
- During coexistence with Gatekeeper (before you remove it) both mutators are
  idempotent "add if absent" — they converge on the same result, so applying
  the MAP first and removing Gatekeeper afterwards is safe.

## Migration steps

1. Apply inside the VKS workload cluster:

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

4. Remove the Gatekeeper path — per the repo README, patch the AddonInstall
   first, then delete it:

   ```bash
   kubectl patch addoninstall gatekeeper-addoninstall -n <supervisor-ns> \
     --type merge -p '{"spec":{"stopMatchingBehavior":"Uninstall"}}'
   kubectl delete addoninstall gatekeeper-addoninstall -n <supervisor-ns>
   ```

   (Or just delete the 5 `Assign` objects and keep the Gatekeeper addon if
   other policies depend on it.)

## Verified on cluster-1 (VKS, k8s v1.36.6+vmware.2)

Validated with server-side dry-runs after removing the 5 Gatekeeper `Assign`
objects, so the MAP was tested in isolation:

| Case | Result |
|---|---|
| Bare pod | all 5 fields injected |
| User sets `runAsUser: 2000` | 2000 kept, other 4 fields injected |
| User sets `capabilities: {}` | `drop: ["ALL"]` added (branch 5a) |
| User sets `drop: ["NET_RAW", "ALL"]` | untouched |
| Two containers, second with partial `securityContext` | both mutated at correct indices |
| Real (non-dry-run) pod create | persisted with all 5 fields |
| Namespace labeled `pod-security.kubernetes.io/enforce: baseline` (gatekeeper-system) | untouched, user values intact |

Note: VKS enforces PSA `restricted` by default on unlabeled namespaces
(opt-outs are the `baseline`/`privileged` labels), which is exactly why these
injections are needed. MAP mutations run before PSA validation, so injected
pods pass `restricted` while user-set-but-invalid values (e.g.
`runAsNonRoot: false`) are still rejected by PSA — same behavior as with
Gatekeeper.

## Rollback

```bash
kubectl delete -f mutating-admission-policy-psa-restricted.yaml
```
