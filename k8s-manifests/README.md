# Kubernetes Manifests for CloudShield Testing

Manifests that exercise CloudShield's deterministic security rules. They live in a
separate repository from the scanner so they can be scanned through the GitHub App
connector without touching application code.

## Directory Structure

```
k8s-manifests/
├── vulnerable/     # Insecure manifests that SHOULD trigger findings
├── secure/         # Hardened manifests that MUST produce ZERO findings
├── edge-cases/     # Ingestion edge cases (unhardened, so findings are expected)
└── README.md
```

## Measured Results

Verified against a running CloudShield (`scripts/dev.ps1 -Up`), AI analysis disabled.
Numbers below are actual output, not targets:

| Set | Files | Findings | Distinct rules |
|-----|-------|----------|----------------|
| `vulnerable/` | 7 | **119** | 34 |
| `secure/` | 7 | **0** | 0 |
| `edge-cases/` | 5 | **50** | 10 |

`vulnerable/` severity split: critical 11, high 38, medium 42, low 28.

`secure/` producing exactly zero findings is the load-bearing assertion: it proves
the rule set has no false positives on correctly hardened input.

`edge-cases/` intentionally contains **unhardened** minimal Pods, so findings are
expected — it tests ingestion (document splitting, missing namespace), not rule
behaviour. Its 50 findings are 5 Pods x 10 container-hardening rules.

## Reproducing

```powershell
$base = "C:\Users\prath\Documents\Projects\CloudSec Project\Cloudsec test repo\k8s-manifests"
$tok = (Invoke-RestMethod -Uri "http://localhost:8080/api/v2/auth/login" -Method Post `
  -Body '{"email":"admin@cloudshield.io","password":"admin"}' `
  -ContentType "application/json").access_token
$h = @{ Authorization = "Bearer $tok" }

$files = Get-ChildItem "$base\vulnerable" -Filter *.yaml | Sort-Object Name
$docs = @(); foreach ($f in $files) { $docs += "---`n" + (Get-Content $f.FullName -Raw) }
$sid = (Invoke-RestMethod -Uri "http://localhost:8080/api/v2/scans" -Method Post -Headers $h `
  -Body (@{ manifest = ($docs -join "`n"); ai_enabled = $false } | ConvertTo-Json) `
  -ContentType "application/json").scan_id
```

Poll `GET /api/v2/scans/{scan_id}` until `status` is `completed`, then read
`GET /api/v2/findings/{scan_id}`.

## Supported Kinds

The validator **fails closed** on any kind it cannot verify, so a single unsupported
document fails the whole manifest. Fixtures must stay within this list:

`Pod`, `Deployment`, `DaemonSet`, `StatefulSet`, `ReplicaSet`, `Job`, `CronJob`,
`Service`, `ConfigMap`, `Secret`, `ServiceAccount`, `Namespace`, `Role`,
`RoleBinding`, `ClusterRole`, `ClusterRoleBinding`, `NetworkPolicy`,
`PersistentVolume`.

Deliberately **not** used, because the validator rejects them:
`Ingress`, `PersistentVolumeClaim`, `StorageClass`, `List`.

`kind: List` is unsupported, so `edge-cases/03-many-resources.yaml` expresses the
same "many resources in one file" scenario as separate `---` documents instead.

## Vulnerable Manifests (`vulnerable/`)

| File | Description |
|------|-------------|
| `01-all-in-one-pod.yaml` | Pod with every hardening control missing |
| `02-deployment-service.yaml` | Insecure Deployment + public NodePort Service |
| `03-rbac-bindings.yaml` | cluster-admin binding, wildcard RBAC, anonymous subject |
| `04-configmaps.yaml` | Secrets leaked into ConfigMap data and env vars |
| `05-networkpolicy-pv.yaml` | Permissive NetworkPolicy + hostPath (unencrypted) PersistentVolume |
| `06-cronjob-daemonset.yaml` | Insecure CronJob and DaemonSet |
| `07-statefulset-job.yaml` | Insecure StatefulSet and Job |

Rules triggered (34 distinct): `BP-LOG`, `CIS-4.3.1`, `CIS-4.4.5`, `CIS-5.1.1`,
`CIS-5.1.2`, `CIS-5.1.3`, `CIS-5.2.1`, `CIS-5.2.3`, `CIS-5.2.4`, `CIS-5.2.5`,
`CIS-5.2.6`, `CIS-5.2.7`, `CIS-5.4.1`, `CIS-5.4.3`, `CIS-5.6.1`, `CIS-5.7.1`,
`CIS-5.7.2`, `CIS-5.7.3`, `K8S-ANON-01`, `K8S-HOST-IPC`, `K8S-HOST-NET`,
`K8S-HOST-PID`, `K8S-NETPOL-01`, `K8S-PSA-01`, `K8S-PSS-06`, `K8S-RUNASUSER-ZERO`,
`NSA-K8s-02`, `NSA-K8s-03`, `NSA-K8s-04`, `NSA-K8s-11`, `NSA-K8s-12`, `NSA-K8s-13`,
`NSA-K8s-15`, `NSA-K8s-17`.

## Secure Manifests (`secure/`)

Hardened equivalents. These MUST produce zero findings.

| File | Description |
|------|-------------|
| `01-all-in-one-pod.yaml` | Hardened Pod: full securityContext, limits, probes, digest-pinned image |
| `02-deployment-service.yaml` | Hardened Deployment + ClusterIP Service |
| `03-rbac-bindings.yaml` | Scoped RBAC, no wildcards, no cluster-admin, no anonymous |
| `04-configmaps-secrets.yaml` | Clean ConfigMap; Secrets consumed via `secretKeyRef` |
| `05-networkpolicy-pv.yaml` | Default-deny NetworkPolicy + CSI-backed encrypted PersistentVolume |
| `06-cronjob-daemonset.yaml` | Hardened CronJob and DaemonSet |
| `07-statefulset-job.yaml` | Hardened StatefulSet and Job |

## Edge Cases (`edge-cases/`)

| File | Description | Expected docs |
|------|-------------|---------------|
| `01-multi-doc.yaml` | Multiple `---` separated documents | 3 |
| `02-empty-doc.yaml` | Comments-only document followed by a valid one | 1 |
| `03-many-resources.yaml` | Several resources in a single file | 3 |
| `04-comments-only.yaml` | No resources at all | 0 |
| `05-no-namespace.yaml` | No explicit namespace (defaults to `default`) | 2 |
