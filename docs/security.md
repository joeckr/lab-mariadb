# Security & Hardened Architecture

This repository targets **Docker Hardened Images (DHI) MariaDB** (`dhi.io/mariadb`) under the Kubernetes **Pod Security Standards (PSS) `restricted`** profile.

---

## DHI MariaDB Specifics

1. **Non-Root UID/GID `65532`**: `dhi.io/mariadb` runs as the unprivileged `mysql` user (`65532:65532`). The chart sets `runAsNonRoot: true`, `runAsUser: 65532`, `runAsGroup: 65532`, and `fsGroup: 65532`.
2. **Data Directory (`/var/lib/mysql`)**: DHI MariaDB sets `MARIADB_DATA_DIR=/var/lib/mysql` and `datadir=/var/lib/mysql`. The chart mounts the persistent volume at `/var/lib/mysql`.
3. **Read-Only Root Filesystem**: Because `readOnlyRootFilesystem: true` is enforced by default, the chart mounts writable `emptyDir` volumes at `/run/mariadb` (where `99-docker.cnf` configures `socket=/run/mariadb/mariadb.sock`), `/run/mysqld`, and `/tmp`.
4. **Minimal Entrypoint**: DHI MariaDB's `docker-entrypoint.sh` initializes the database using `MARIADB_ROOT_PASSWORD` (or `MARIADB_ROOT_PASSWORD_FILE`) and supports optional `MARIADB_OPTIONS` via `extraEnv`. Application databases and users should be provisioned after startup (e.g. by application migrations or a dedicated init job).
5. **Authenticated Socket Probes**: Liveness and readiness probes run `MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb-admin --protocol=socket -uroot ping` against `/run/mariadb/mariadb.sock` without passing credentials on the command line.

---

## Kubernetes PSS `restricted` Compliance Matrix

| Security Dimension | Restricted Standard Requirement | Implementation in `deploy/helm/` |
|---|---|---|
| **Workload Execution** | Non-root UID (`runAsNonRoot: true`) | `runAsNonRoot: true`, `runAsUser: 65532`, `runAsGroup: 65532`, `fsGroup: 65532` |
| **Root Filesystem** | Read-only root filesystem | `readOnlyRootFilesystem: true` with `emptyDir` at `/run/mariadb`, `/run/mysqld`, and `/tmp` |
| **Capabilities** | Drop `ALL` capabilities | `capabilities.drop: ["ALL"]` |
| **Privilege Escalation** | Prohibited | `allowPrivilegeEscalation: false` |
| **Seccomp Profile** | `RuntimeDefault` or `Localhost` | `seccompProfile: { type: RuntimeDefault }` |
| **Service Account Token** | Disabled unless required | `automountServiceAccountToken: false` |
| **Port Binding** | Unprivileged (> 1024) | Listens on TCP port `3306` |
| **Network Isolation** | Restrict ingress to DB port | Optional `NetworkPolicy` restricting TCP `3306` |
