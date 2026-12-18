# Pull Request Description — SET A (AI316B)

- **Student Name:** Vansh Karnwal
- **Branch / Year / Section:** CSE-AI, 3rd Year, Section D
- **University Roll Number:** `202401100300274`
- **Forked Repository:** https://github.com/Vanshkarnwal28/SSED-ESE-Set-A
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
