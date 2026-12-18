# Testing & Validation

---

## 1. Static Checks & Linting

Run all local checks (`helm lint`, `trivy config`, `yamllint`, `actionlint`, `zizmor`, `betterleaks`):

```sh
mise run hk
```

Or run individual chart checks:

```sh
mise run helm-l
mise run helm-t
mise run trivy-config
```

---

## 2. Local Container Validation (`compose.yml`)

```sh
# Defaults MARIADB_ROOT_PASSWORD to "changeme"
mise run compose
mise run logs

# Verify readiness
podman exec lab-mariadb /bin/bash -ec 'MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb-admin --protocol=socket -uroot ping'

# Teardown
mise run down
```

---

## 3. Kubernetes Cluster Validation

Ensure your `kubectl` context targets a cluster with PSS `restricted` enforced on the target namespace, create a test secret, and install the chart:

```sh
kubectl create secret generic lab-mariadb-credentials \
  --from-literal=MARIADB_ROOT_PASSWORD="changeme" # betterleaks:allow

helm install test deploy/helm/ \
  --set auth.existingSecret=lab-mariadb-credentials

# Check pod status and events for PSS compliance
kubectl get pods -l app.kubernetes.io/instance=test
kubectl describe pod -l app.kubernetes.io/instance=test

# Verify readiness inside the pod
kubectl exec test-mariadb-0 -- /bin/bash -ec 'MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb-admin --protocol=socket -uroot ping'

# Cleanup
mise run helm-u
kubectl delete secret lab-mariadb-credentials
```
