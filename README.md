# lab-mariadb

Source of truth for deploying **Docker Hardened Images (DHI) MariaDB** (`dhi.io/mariadb`), centered on a hardened, Kubernetes PSS `restricted`-compliant Helm chart published as an OCI artifact to GHCR via Semantic Release.

---

## Features

- **Hardened Helm Chart (`deploy/helm/`)**:
  - Deploys `dhi.io/mariadb` as a `StatefulSet` (or `Deployment` for local `podman play kube`) with both a `ClusterIP` Service and a headless Service.
  - Enforces Kubernetes Pod Security Standards (`restricted`): non-root UID/GID `65532`, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `RuntimeDefault` seccomp, and `automountServiceAccountToken: false`.
  - Mounts `/var/lib/mysql` for persistence plus `emptyDir` volumes at `/run/mariadb`, `/run/mysqld`, and `/tmp`.
  - Local Unix socket `mariadb-admin` liveness and readiness probes using `MYSQL_PWD` (no plaintext password in process arguments).
  - External Secrets friendly (`auth.existingSecret`) and optional `NetworkPolicy`.
- **Local Compose (`compose.yml`)**:
  - Spin up `dhi.io/mariadb` locally with `read_only: true`, UID/GID `65532`, and `cap_drop: [ALL]` for quick verification.
- **Automated Releases & CI (`.github/workflows/`)**:
  - Powered by [`joeckr/ci-templates`](https://github.com/joeckr/ci-templates):
    - `lint.yml`: `actionlint` and `commitlint` (Conventional Commits).
    - `security.yml`: `betterleaks`, `trivy-config` (`deploy/`), and `zizmor`.
    - `release.yml`: Semantic Release tagging, `deploy/helm/Chart.yaml` version bump, GitHub Release notes, and OCI Helm chart push to GHCR (`oci://ghcr.io/joeckr/charts/lab-mariadb`).
    - `test_release.yml`: PR dry-run preview for Semantic Release and Helm chart packaging.

---

## Versioning Strategy

This chart uses **independent SemVer versioning** managed by Semantic Release, decoupled from the upstream DHI MariaDB image tag:

- `Chart.yaml` `version`: Managed automatically by `semantic-release` from Conventional Commits (`fix:`, `feat:`, `feat!:`).
- `values.yaml` `image.tag`: Explicitly pins the DHI MariaDB image tag (e.g. `11.8-debian13`, `11.8.10-debian13`, `11.4-debian13`, `12-debian13`).

Keeping the chart version independent allows chart fixes, schema changes, and security updates to release cleanly without colliding with upstream MariaDB version numbers or non-SemVer DHI tag suffixes.

---

## Documentation

Extended guides live under [`docs/`](docs/README.md):

- [Deployment Methods](docs/deployment.md) — Local Compose and Kubernetes via Helm (OCI and local).
- [GitOps (Flux CD & External Secrets)](docs/gitops.md) — Reconciling the OCI chart with Flux CD and ESO secret injection.
- [Security & Hardened Architecture](docs/security.md) — DHI MariaDB specifics (UID `65532`, `/var/lib/mysql`, `/run/mariadb` socket, read-only rootfs) and Kubernetes PSS `restricted` compliance.
- [Testing & Validation](docs/testing.md) — Local Compose, `helm lint`/`template`, and live Kubernetes cluster verification.

---

## Directory Structure

```text
.
├── .github/
│   ├── dependabot.yml
│   └── workflows/
│       ├── lint.yml                 # Lints workflows and commit messages
│       ├── security.yml             # Secret scanning, Trivy IaC, and zizmor
│       ├── release.yml              # Semantic release and OCI Helm chart push to GHCR
│       └── test_release.yml         # PR dry-run for releases and chart packaging
├── deploy/
│   └── helm/
│       ├── Chart.yaml               # Helm chart definition
│       ├── values.yaml              # Default configuration values for dhi.io/mariadb
│       ├── .helmignore              # Ignore rules for chart packaging
│       └── templates/               # StatefulSet/Deployment, Service, Secret, NetworkPolicy
├── docs/
│   ├── README.md
│   ├── deployment.md
│   ├── gitops.md
│   ├── security.md
│   └── testing.md
├── compose.yml                      # Local DHI MariaDB container definition
├── hk.pkl                           # hk git hooks and checks
├── mise.toml                        # Mise tools and tasks
└── README.md
```

---

## Quick Start & Tasks

```bash
# Install tools and git hooks
mise run install

# Lint and render the Helm chart
mise run helm-l
mise run helm-t
```

| Task | Description | Command |
|---|---|---|
| `install` | Install tools, set up git hooks, and apply GitHub repo settings | `hk install --mise` |
| `hk` (or `check`) | Run all linters and hook checks | `hk check --all` |
| `compose` | Start local DHI MariaDB with Podman Compose | `podman compose up -d` |
| `down` | Stop local Podman Compose stack | `podman compose down` |
| `play` | Render chart as Deployment and run locally via Podman Play | `podman play kube rendered.yaml --publish-all` |
| `play-d` | Stop local Podman Play stack | `podman play kube rendered.yaml --down` |
| `logs` | View Podman Compose logs | `podman compose logs -f` |
| `helm-d` | Build Helm chart dependencies | `helm dependency build deploy/helm/` |
| `helm-l` | Lint Helm chart | `helm lint deploy/helm/` |
| `helm-t` | Render Helm chart templates to `rendered.yaml` | `helm template test deploy/helm/ > rendered.yaml` |
| `helm-i` | Install Helm chart to current Kubernetes cluster | `helm install test deploy/helm/` |
| `helm-u` | Uninstall Helm chart release from cluster | `helm uninstall test` |
| `trivy-config` | Scan `deploy/` for IaC misconfigurations | `trivy config --severity CRITICAL,HIGH --exit-code 1 deploy` |
| `trivy-fs` | Scan repository filesystem for security vulnerabilities | `trivy fs .` |

---

## Conventional Commits & Releases

Commits must follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:
- `feat: ...` -> **minor** release (`0.1.0` -> `0.2.0`)
- `fix: ...` -> **patch** release (`0.1.0` -> `0.1.1`)
- `feat!: ...` -> **major** release
- `chore:`, `docs:`, `ci:`, `test:`, `refactor:` -> No release bump

Merging to `main` triggers `release.yml`, which computes the next semantic version, updates `deploy/helm/Chart.yaml`, creates a Git tag and GitHub Release, and packages and pushes the Helm chart to GHCR.

## License

Please refer to the `LICENSE` file for details.
