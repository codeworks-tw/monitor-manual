# Monitor Manual

## Directory Overview

- **`master/`**  
  Contains the main monitoring infrastructure setup including Docker configurations for Prometheus, Grafana, and additional services like report generation and headless Chrome. Includes various docker-compose configurations for different deployment scenarios.

- **`target/`**  
  Contains deployment configurations for monitoring targets, including Docker setup and Nginx configuration for secure access to monitoring endpoints.

- **`monitor-report-cloud-function/`**  
  Contains the source code for a Cloud Run function that generates monitoring reports

## Notes

### 2026-11-29: FivetotheTenth (FTT) monitoring removed

The FTT contract ended, so its VMs (`fivetothetenth-456202`) are no longer monitored:

- Removed the `target` stack (`monitor_node_exporter`, `monitor_cadvisor`, `monitor_nginx`) from `prd-01`, `prd-02`, `prd-03`, `dev-01` and `db-01`.
- `monitor-master` now scrapes only its own `localhost:8080` target.
- FTT alert rules (`FTT.json`) are set to `noDataState: OK` until they are deleted.
- Git history was rewritten to remove secrets (`git filter-repo` + force push). Re-clone, or run `git fetch && git reset --hard origin/main`.

### Lessons

- **The live config is on `monitor-master` (`/opt/monitor-manual`), not in git.** Check it before trusting the repo.
- **Secrets stay out of git (the repo is public):** `master/.env`, `master/config/prometheus.yml`, `target/.htpasswd`, and the Discord webhook URLs in `cp-*.yaml`.
- **Remove a target in Prometheus and on the VM at the same time.** If the VM's containers stop while Prometheus still scrapes it, `up` records 0 and the monthly availability drops.
- **Edit `prometheus.yml` with `nano`, not `vim`** (it is a single-file bind mount), then reload with `docker kill -s HUP prometheus`, without restarting.
- **Provisioned alert rules are read only at startup.** Restart `grafana` after editing them. Delete a rule through `deleteRules`, not by removing its file.
- **The monthly report can be triggered by hand.** POST to the Cloud Run service with explicit `summary_instances` and `"shutdown_instance": true` (otherwise the temp renderer VM keeps running). See `monitor-report-cloud-function/readme.md`.
