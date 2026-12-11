# Zero-Trust GitOps & DevSecOps Platform

> Verifiable software supply chain and progressive delivery on Kubernetes

**Status: Design blueprint — implementation, deployment and test evidence pending.** This repository documents intended architecture and engineering acceptance criteria. No running infrastructure or validated results are claimed.

## Problem and objectives

Build a software delivery platform that admits only approved, signed artifacts and promotes releases based on measurable health. A small HTTP service is sufficient.

## Architecture

![Proposed architecture](docs/architecture.svg)

Pull requests run test and security gates. A trusted release workflow publishes immutable image digests, generates an SBOM, signs artifacts and records provenance. A GitOps change updates the desired digest. Argo CD reconciles it, Kyverno verifies admission, and Argo Rollouts uses metrics to promote or abort the canary.

See [architecture notes](docs/architecture.md) and [editable Graphviz source](docs/architecture.dot).

## Technology stack

Terraform, GKE, GitHub Actions, Semgrep, Gitleaks, Trivy, Syft, Cosign, Artifact Registry, Argo CD, Kyverno, Argo Rollouts, Helm and Prometheus.

## Security controls

| Control | Planned implementation |
|---|---|
| CI trust | Pin actions to commit SHAs, restrict workflow permissions and avoid running untrusted PR code with privileged credentials. |
| Artifacts | Require image digest, keyless signature tied to approved workflow identity and issuer; publish SBOM and provenance. |
| Admission | Reject privileged/root containers and unsigned images; enforce resource limits, approved registries and restricted Pod Security Standards. |
| Access | Use federated cloud credentials, namespace-scoped RBAC, protected environments and reviewed production changes. |
| Secrets | Use Secret Manager; prevent secrets in logs and Git history. |

## Delivery roadmap

1. [ ] Provision cluster and registry; deploy a sample API and Helm chart.
2. [ ] Create PR CI for tests, secret detection, SAST and dependency/image scanning with explicit vulnerability thresholds.
3. [ ] Configure trusted release workflow with OIDC, SBOM, signature and provenance.
4. [ ] Install Argo CD and Kyverno; verify policies in audit then enforce mode.
5. [ ] Set up Argo Rollouts with a compatible traffic provider, Prometheus analysis and GitOps rollback workflow.

## Validation and acceptance criteria

All scenarios below are planned tests, not completed results.

| Scenario | Expected outcome |
|---|---|
| Seeded test vulnerability | Policy gate blocks promotion. |
| Fake test secret | Gitleaks fails CI. |
| Unsigned or wrong-identity image | Kyverno denies admission. |
| Canary produces errors | Analysis fails and rollout aborts; Git desired state is reverted by approved workflow. |
| Healthy canary | Release progresses and service remains available. |

### Operational targets

Measure pipeline duration, deployment lead time, canary error rate, rollback time and blocked policy violations.

## Planned repository layout

```text
.github/workflows/      CI, security checks, releases
applications/           Application or demo service
infrastructure/         Terraform modules and environment configuration
kubernetes/              Helm charts and manifests
gitops/                  Desired-state delivery configuration
security/                Threat model and policies
observability/           Dashboards, SLOs and alerts
tests/                   Integration, security and failure tests
scripts/                 Bootstrap, validation and teardown
docs/                    Architecture, ADRs and runbooks
evidence/                Redacted deployment and test results
```

Only documentation and diagrams are included at this stage. Add implementation directories as work progresses.

## Deployment plan

Use a dedicated sandbox cloud project and billing budget; configure a remote Terraform state backend, short-lived deployment identity and separate staging/production configuration. Validate Terraform plans, apply only to approved environments, then bootstrap GitOps and verify application health. Record actual deployment commands and outputs after implementation. Run destructive tests only on isolated resources; tear down billable resources when the demo ends.

## Trade-offs and limitations

Do not treat signing alone as proof of safety. Pin expected identity and enforce policy. GitOps desired-state reversal is separate from traffic rollback. Avoid weakening security controls to make demos pass.

## Definition of done

- [ ] Repeatable provisioning and working cloud endpoint
- [ ] Automated CI/CD and security controls with negative tests
- [ ] Observability, actionable alerts and operational runbooks
- [ ] Measured failure recovery and redacted evidence
- [ ] Cost estimate, teardown procedure and documented trade-offs
- [ ] Recorded demo with reproducible setup instructions

## References for implementation

- https://docs.github.com/en/actions/security-for-github-actions
- https://kyverno.io/docs/
- https://argo-rollouts.readthedocs.io/
