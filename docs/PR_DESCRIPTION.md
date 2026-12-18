# SET A ESE Submission – Vansh Karnwal (202401100300274)

- **Student Name:** Vansh Karnwal
- **Branch / Year / Section:** CSE-AI, 3rd Year, Section D
- **University Roll Number:** `202401100300274`
- **Forked Repository:** https://github.com/Vanshkarnwal28/SSED-ESE-Set-A
- **Pull Request URL:** https://github.com/atindeRR/SSED-ESE-Set-A/pull/13
- **Docker Hub Images:**
  - Backend: `vanshkarnwal28/bookstore-backend:v1` (`latest`)
  - Frontend: `vanshkarnwal28/bookstore-frontend:v1` (`latest`)
- **Kubernetes Cluster & Access URLs:**
  - Cluster: Kind (`v1.37.0`)
  - Frontend URL: `http://localhost:8080` (via `kubectl port-forward -n bookstore svc/frontend 8080:80` or NodePort `30081`; Ingress `bookstore.local` defined in `k8s/07-ingress.yaml`)
  - Prometheus URL: `http://localhost:9090` (NodePort `30090`)
  - Grafana URL: `http://localhost:3001` (NodePort `30300`, dashboard: `Online Bookstore Monitoring`)

## Summary of Completed Tasks

### Q1 — Containerization & Kubernetes Deployment
- Created optimized `backend/Dockerfile` (`node:20-alpine`, non-root user, env-based PostgreSQL connection string) and multi-stage `frontend/Dockerfile` (`node:20-alpine` builder -> `nginx:1.27-alpine`).
- Updated `frontend/src/main.jsx` and `frontend/nginx.conf` so relative `/api/`, `/health`, and `/metrics` requests proxy seamlessly to `backend:3000` in Kubernetes.
- Enhanced `backend/src/server.js` with DB startup retry, DB-backed `/health` check, and `/api/simulate-error` for controlled 5xx alert verification.
- Built and pushed multi-arch (`linux/amd64`, `linux/arm64`) images to Docker Hub (`vanshkarnwal28/bookstore-backend:v1`, `vanshkarnwal28/bookstore-frontend:v1`).
- Created and applied standard Kubernetes manifests in `k8s/`: `Namespace` (`bookstore`), `ConfigMap`, `Secret`, `PersistentVolumeClaim` (`postgres-pvc`, `Bound`), `Deployment` + `ClusterIP` Services for `postgres` and `backend` (using Service DNS `postgres.bookstore.svc.cluster.local`), `Deployment` + `NodePort` Service for `frontend`, `Ingress`, and `HPA`.
- Verified `GET /api/books` and `POST /api/orders` end-to-end through the deployed frontend.

### Q2 — Monitoring, Dashboarding & Alerting
- Configured `prometheus/prometheus.yml` and deployed Prometheus, `kube-state-metrics`, and Grafana in `k8s/monitoring/`.
- Verified all scrape targets (`bookstore-backend`, `kube-state-metrics`, `kubernetes-cadvisor`, `prometheus`) are `UP`.
- Executed and documented all 3 required PromQL queries.
- Created and exported the **Online Bookstore Monitoring** Grafana dashboard (`grafana/online-bookstore-monitoring-dashboard-export.json`) with all 4 required panels.
- Configured and verified the `High HTTP 5xx Error Rate` Grafana alert rule (`>5%` for `2m` with minimum-traffic guard `$D > 0.01`), demonstrating its transition to `Firing` under controlled 5xx traffic.
- Captured live screenshots in `docs/screenshots/`.

## Completion Checklist (22 Tasks)

- [x] Fork official Set A repository into personal GitHub account and clone the fork
- [x] Review frontend/backend source and pass PostgreSQL connection string via environment variables
- [x] Create optimized backend Dockerfile (`node:20-alpine`, non-root user)
- [x] Create multi-stage frontend Dockerfile (`node:20-alpine` -> `nginx:1.27-alpine`)
- [x] Build, tag, and push multi-arch frontend and backend images to Docker Hub
- [x] Create Kubernetes Namespace `bookstore`
- [x] Create Deployments for `frontend`, `backend`, and `postgres`
- [x] Create `ClusterIP` Services for `backend` and `postgres`
- [x] Expose `frontend` via `NodePort` (`30081`) and configure `Ingress` (`bookstore.local`)
- [x] Create `ConfigMap` (`bookstore-config`) with Service DNS `postgres.bookstore.svc.cluster.local`, DB name, and port
- [x] Create `Secret` (`bookstore-secret`) for PostgreSQL username and password
- [x] Create `PersistentVolumeClaim` (`postgres-pvc`, `Bound`) and verify PostgreSQL persistence across Pod replacement
- [x] Configure CPU/memory requests & limits and `/health` liveness & readiness probes
- [x] Verify end-to-end book catalogue (`GET /api/books`) and demo order (`POST /api/orders`) through frontend
- [x] Verify backend `/metrics` endpoint exposes `http_requests_total` and Node.js process metrics
- [x] Configure Prometheus to scrape `backend` in `bookstore`, `kube-state-metrics`, and kubelet cAdvisor
- [x] Verify all Prometheus scrape targets report `UP`
- [x] Execute and document all three required PromQL queries with live outputs
- [x] Connect Grafana to Prometheus and create **Online Bookstore Monitoring** dashboard with all 4 panels
- [x] Export Grafana dashboard JSON (`grafana/online-bookstore-monitoring-dashboard-export.json`)
- [x] Configure Grafana alert rule (`High HTTP 5xx Error Rate` > 5% for 2m with minimum-traffic guard) and verify `Firing` state
- [x] Capture deployment/monitoring screenshots, document setup in `README.md`, and push commits to fork
