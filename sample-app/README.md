# Sample app

One 3-tier application used from Day 2 through the capstone (Manual 14.1: presentation,
application and data tiers). Node.js, per Lab 4.5 and the Installation Checklist.

| Tier | Folder | Notes |
|---|---|---|
| Presentation | `frontend/` | Builds to `dist/` |
| Application | `api/` | Node.js; exposes `/healthz`, `/ready`, `/metrics` (RED metrics for Day 4) |
| Data | `db/` | Postgres schema + seed data (managed database in the capstone) |

## Lab hooks
- `Dockerfile.naive` — single-stage starting point for Lab 4.5.
- `SLOW_START_SECONDS` — simulated slow start for the probes lab (Day 2).
- `ERROR_RATE` / latency settings — drive the canary gate (Day 3) and RED dashboard (Day 4).
- `chart/` — Helm chart: Deployment, Service, Ingress, ConfigMap, Secret, resource limits (Manual 14.1).
- `docker-compose.yml` — local verification of all tiers (Manual 14.3 Step 3).

## Status
- [ ] frontend
- [ ] api
- [ ] db
- [ ] Dockerfile.naive
- [ ] docker-compose.yml
- [ ] chart
