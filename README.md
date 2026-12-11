# SafeMigrate GitOps

Deployment configuration for:

- Python/FastAPI SafeMigrate backend: [`kavix/safemigrate`](https://github.com/kavix/safemigrate)
- Flutter client: [`kavix/safemigrate-app`](https://github.com/kavix/safemigrate-app)

The repository uses Kustomize overlays and is suitable for Argo CD or another
pull-based GitOps controller. Credentials are intentionally not stored here.

## Layout

```text
apps/safemigrate/base/       shared namespace, config, services, deployments
apps/safemigrate/overlays/dev development image/config overrides
apps/safemigrate/overlays/prod production image/config overrides
argocd/application.yaml      Argo CD Application template
```

## Deploy with Kustomize

```bash
kubectl apply -k apps/safemigrate/overlays/dev
kubectl apply -k apps/safemigrate/overlays/prod
```

Before production deployment:

1. Publish immutable backend and app images and replace the placeholder image
   tags in the production overlay.
2. Create the `safemigrate-secrets` Secret out of band using the keys in
   `apps/safemigrate/base/secret.example.yaml`.
3. Set the real host and TLS issuer in the production overlay.
4. Review resource limits, network policy, backups, and database connectivity.

## Argo CD

Edit `argocd/application.yaml` with the cluster namespace and repository
revision, then apply it from an admin-controlled Argo CD context. The example
uses automated sync with prune and self-heal; review those policies for the
target cluster before enabling them.

## Security

- Never commit `.env`, API keys, Gemini credentials, admin keys, or database
  passwords.
- Keep the backend API private where possible and expose only the intended web
  entry point.
- The backend must retain its deterministic verdict and privacy rules; GitOps
  manifests must not bypass authentication, rate limits, or source citations.
