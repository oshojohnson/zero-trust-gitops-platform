# Architecture and engineering decisions

**Status:** Proposed; subject to validation during implementation.

![Architecture](architecture.svg)

## Component interactions

Pull requests run test and security gates. A trusted release workflow publishes immutable image digests, generates an SBOM, signs artifacts and records provenance. A GitOps change updates the desired digest. Argo CD reconciles it, Kyverno verifies admission, and Argo Rollouts uses metrics to promote or abort the canary.

## Components

- **Pull request
Protected branch**
- **GitHub Actions
Test + SAST + scans**
- **Artifact Registry
Digest + SBOM + signature**
- **GitOps repository
Reviewed desired state**
- **Argo CD
Reconcile**
- **Kyverno
Verify admission**
- **Argo Rollouts
Canary + traffic control**
- **Prometheus
Health analysis**
- **Stable release**
- **Abort / revert**

## Trust boundaries and controls

| Boundary | Intended control |
|---|---|
| CI trust | Pin actions to commit SHAs, restrict workflow permissions and avoid running untrusted PR code with privileged credentials. |
| Artifacts | Require image digest, keyless signature tied to approved workflow identity and issuer; publish SBOM and provenance. |
| Admission | Reject privileged/root containers and unsigned images; enforce resource limits, approved registries and restricted Pod Security Standards. |
| Access | Use federated cloud credentials, namespace-scoped RBAC, protected environments and reviewed production changes. |
| Secrets | Use Secret Manager; prevent secrets in logs and Git history. |

## Design decisions and constraints

Do not treat signing alone as proof of safety. Pin expected identity and enforce policy. GitOps desired-state reversal is separate from traffic rollback. Avoid weakening security controls to make demos pass.

Use immutable artifact references, environment-scoped credentials and declarative infrastructure. Prefer managed services where practical. Document any lab-only substitutions and their impact on production readiness.

## Verification plan

| Scenario | Expected outcome |
|---|---|
| Seeded test vulnerability | Policy gate blocks promotion. |
| Fake test secret | Gitleaks fails CI. |
| Unsigned or wrong-identity image | Kyverno denies admission. |
| Canary produces errors | Analysis fails and rollout aborts; Git desired state is reverted by approved workflow. |
| Healthy canary | Release progresses and service remains available. |

Measure pipeline duration, deployment lead time, canary error rate, rollback time and blocked policy violations.

## Evidence to collect

Record commit SHA, environment, deployment timestamp, relevant pipeline runs, sanitised screenshots, failure timeline and measured outcomes. Do not commit secrets, private keys, customer data, Terraform state or unredacted logs.

## Diagram maintenance

With Graphviz installed, run from the repository root:

```bash
dot -Tsvg docs/architecture.dot -o docs/architecture.svg
```
