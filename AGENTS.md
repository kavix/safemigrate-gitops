# SafeMigrate GitOps Agent Instructions

- This repository contains deployment configuration only. Do not copy backend
  source code, user data, API keys, or generated credentials into it.
- Keep manifests valid with `kubectl kustomize` or `kustomize build`.
- Use immutable image tags or digests for production; `latest` is development
  only.
- Keep secrets out of Git. Update `secret.example.yaml` when a new required
  variable is introduced, but never add its value.
- Preserve backend safety properties: no PII persistence changes, no removal of
  rate limiting/authentication, and no replacement of deterministic verdicts
  with model output.
- Review ingress, CORS, resource limits, probes, TLS, and namespace boundaries
  before production changes.
- Commits must use `kavix <kavix@yahoo.com>` and include the sign-off
  `Signed-off-by: kavix <kavix@yahoo.com>`.
