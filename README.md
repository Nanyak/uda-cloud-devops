# Coworking Analytics Service

A Flask-based analytics API deployed on AWS EKS, built and shipped via AWS CodeBuild and ECR.

---

## Architecture Overview

```
GitHub / S3  →  AWS CodeBuild  →  AWS ECR  →  EKS (Kubernetes)
                                                    ↕
                                             PostgreSQL (K8s)
                                                    ↕
                                           AWS CloudWatch Logs
```

- **Application**: Flask API (`analytics/`) serving two endpoints — daily usage and per-user visit reports — backed by a PostgreSQL database.
- **Database**: PostgreSQL running as a Kubernetes Deployment with a PersistentVolume for durable storage, exposed inside the cluster via a ClusterIP Service.
- **CI/CD**: AWS CodeBuild pulls source, builds a Docker image, and pushes it to ECR on every triggered build. Image tags are driven by `$CODEBUILD_BUILD_NUMBER` for traceability.
- **Kubernetes**: The app runs as a Deployment behind an AWS LoadBalancer Service. Configuration is separated into a ConfigMap (non-sensitive) and a Secret (credentials).
- **Observability**: AWS CloudWatch Container Insights collects container stdout/stderr logs from the EKS node group via the `amazon-cloudwatch-observability` addon.

---

## Repository Structure

```
.
├── analytics/               # Application source
│   ├── Dockerfile           # Container build definition
│   ├── app.py               # Flask routes and scheduler
│   ├── config.py            # DB connection via SQLAlchemy
│   └── requirements.txt     # Python dependencies
├── buildspec.yml            # CodeBuild pipeline definition
├── db/                      # SQL seed files (run once at setup)
│   ├── 1_create_tables.sql
│   ├── 2_seed_users.sql
│   └── 3_seed_tokens.sql
├── k8s/                     # Kubernetes manifests
│   ├── configmap.yaml       # DB_HOST, DB_PORT, DB_NAME
│   ├── secret.yaml          # DB_USERNAME, DB_PASSWORD
│   ├── deployment.yaml      # App deployment + resource limits
│   └── service.yaml         # LoadBalancer on port 5153
├── postgresql-deployment.yaml
├── postgresql-service.yaml
├── pv.yaml
└── pvc.yaml
```

---

## Build & Deploy Pipeline

### How It Works

`buildspec.yml` defines three phases executed by CodeBuild:

1. **pre_build** — Authenticates Docker to ECR using `aws ecr get-login-password`. Sets `IMAGE_TAG=$CODEBUILD_BUILD_NUMBER` so every build produces a uniquely tagged image.
2. **build** — Runs `docker build` against `analytics/` (where the Dockerfile lives), then tags the image with both the build number and `latest`.
3. **post_build** — Pushes both tags to ECR.

The CodeBuild environment variable `AWS_ACCOUNT_ID` is set in the project configuration (not hardcoded in source). The IAM role attached to CodeBuild has scoped ECR push permissions.

### Releasing a New Build

1. Update application code in `analytics/`.
2. Push changes to the source repository (or re-upload to the S3 source bucket).
3. Click **Start Build** in CodeBuild (or configure a webhook for automatic triggers).
4. Once the build succeeds, update the image tag in `k8s/deployment.yaml` to the new build number:
   ```yaml
   image: 126941157669.dkr.ecr.us-east-1.amazonaws.com/coworking-analytics:<NEW_BUILD_NUMBER>
   ```
5. Apply the change:
   ```bash
   kubectl apply -f k8s/deployment.yaml
   ```
   The deployment uses `strategy: Recreate` — the existing pod is terminated before the new one starts. This avoids scheduling conflicts on single-node clusters but means a brief downtime window. Switch to `RollingUpdate` with a multi-node cluster for zero-downtime deploys.

---

## Environment Configuration

The app reads these environment variables at startup (see `config.py`):

| Variable | Source in K8s | Description |
|---|---|---|
| `DB_HOST` | ConfigMap | PostgreSQL service DNS (`my-postgresql.default.svc.cluster.local`) |
| `DB_PORT` | ConfigMap | `5432` (internal cluster port, not the forwarded port) |
| `DB_NAME` | ConfigMap | Database name |
| `DB_USERNAME` | Secret | Database user |
| `DB_PASSWORD` | Secret | Database password |

ConfigMap values are safe to commit. Secret values should never be committed in plaintext — use `kubectl create secret` or a secrets manager in production.

---

## Infrastructure Notes

### Recommended Instance Type

`t3.medium` (2 vCPU / 4 GB RAM) is appropriate for this workload. The app itself is lightweight (128–256 Mi RAM, 100–250m CPU as configured), but the node also runs PostgreSQL and system pods. A `t3.small` is too constrained for co-located DB + app; `t3.medium` provides headroom without over-provisioning.

### Cost Considerations

- **Right-size the node group**: A single `t3.medium` spot instance covers dev/staging. Spot instances cut on-demand cost by ~60–70% for stateless workloads; the PostgreSQL pod should stay on on-demand to avoid data loss on interruption.
- **ECR lifecycle policies**: Add a policy to expire untagged images and keep only the last N build-numbered tags. Storing hundreds of layers accumulates storage cost silently.
- **Scale to zero in non-prod**: Set EKS node group `minSize=0` and use a scheduled scale-down outside business hours. CloudWatch alarms can trigger Auto Scaling to bring it back up.

---

## Observability

Container logs are shipped to CloudWatch via the `amazon-cloudwatch-observability` EKS addon (Fluent Bit DaemonSet). Logs appear under:

```
/aws/containerinsights/my-cluster/application
```

The app logs DB query results and errors at `INFO`/`ERROR` level via Flask's logger. The background scheduler (APScheduler) runs `get_daily_visits()` every 30 seconds and logs results, providing a continuous heartbeat visible in CloudWatch.

---

## Local Development

```bash
# Port-forward the in-cluster database
kubectl port-forward service/my-postgresql 5434:5432 &

# Run the app
cd analytics/
DB_USERNAME=postgres DB_PASSWORD=postgres DB_HOST=127.0.0.1 DB_PORT=5434 DB_NAME=postgres python app.py

# Verify
curl http://127.0.0.1:5153/api/reports/daily_usage
curl http://127.0.0.1:5153/api/reports/user_visits
```

**Note**: Werkzeug must be pinned to `2.3.7` — Flask 2.2.2 is incompatible with Werkzeug 3.x (`url_quote` was removed).

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/health_check` | Liveness — returns `ok` |
| GET | `/readiness_check` | Readiness — queries DB, returns `ok` or `failed` (500) |
| GET | `/api/reports/daily_usage` | Check-ins grouped by date |
| GET | `/api/reports/user_visits` | Visit counts per user with join date |
# updated Sun Apr 26 01:18:03 SEAST 2026
# build Sun Apr 26 01:29:38 SEAST 2026
# webhook trigger Sun Apr 26 01:41:57 SEAST 2026
