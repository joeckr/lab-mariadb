# Deployment Methods

[`deploy/helm/`](../deploy/helm/) is the single source of truth for deploying `dhi.io/mariadb` to Kubernetes, paired with a root [`compose.yml`](../compose.yml) for quick local verification.

---

## 1. Kubernetes via Helm (Published OCI Chart)

Once released, install directly from GHCR:

```sh
helm install mariadb oci://ghcr.io/joeckr/charts/lab-mariadb \
  --version 0.1.0 \
  --namespace database \
  --create-namespace \
  --set auth.existingSecret=mariadb-credentials
```

### Registry Pull Secret (`dhi.io`)

If your cluster requires authentication to pull from `dhi.io`, create a `docker-registry` secret and pass it via `imagePullSecrets`:

```sh
kubectl create secret docker-registry dhi-pull-secret \
  --namespace database \
  --docker-server=dhi.io \
  --docker-username="<username>" \
  --docker-password="<token>"
```

```yaml
imagePullSecrets:
  - name: dhi-pull-secret
```

### Local Chart Install

```sh
# Lint and render templates
mise run helm-l
mise run helm-t

# Install to current kubectl context (provide an existingSecret or set secret.create=true + auth.rootPassword)
helm install lab-mariadb deploy/helm/ \
  --set auth.existingSecret=mariadb-credentials
```

---

## 2. Local Container (`compose.yml`)

Use [`compose.yml`](../compose.yml) to test `dhi.io/mariadb` locally without a cluster:

```sh
# Start container in detached mode (defaults MARIADB_ROOT_PASSWORD to "changeme")
mise run compose

# Follow logs
mise run logs

# Stop and remove container
mise run down
```
