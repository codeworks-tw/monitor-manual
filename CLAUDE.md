# monitor-manual

Prometheus + Grafana monitoring for CodeWorks GCP VMs, plus the monthly report generator.

## Where things run

| Part | Where |
|---|---|
| `master/` (Prometheus, Grafana, nginx, certbot) | VM `monitor-master`, project `codeworks-457009`, zone `asia-east1-c`, path `/opt/monitor-manual/master`, compose file `docker-compose-light.yml` |
| `target/` (node-exporter, cadvisor, nginx on `:8080`) | Each monitored VM. Since 2026-11-29 only `monitor-master` itself |
| `monitor-report-cloud-function/` | Cloud Run `monthly-report-generator` (`asia-east1`). Each run creates a temp VM `monitor-report-renderer-temp` (`10.139.0.3`) from machine image `monitor-report-renderer` |
| Grafana UI | `https://monitor.codeworkstw.com` |

## Rules

- **The live config on `monitor-master` is the source of truth.** Diff it against the repo before editing; the repo has drifted before.
- **The repo is public. Never commit secrets.** Keep them in the git-ignored files on the host and locally: `master/.env` (`GF_SECURITY_ADMIN_PASSWORD`), `master/config/prometheus.yml` (basic auth), `target/.htpasswd`. The Discord webhook URLs in `alerting/cp-*.yaml` stay `url: -` in git.
- **Don't `git pull` on `monitor-master` without care.** Its clone still has the history from before 2026-11-29, where `master/config/prometheus.yml` was tracked; `reset --hard` to the new `main` deletes the live file. Back up `prometheus.yml` and `alerting/` and create `master/.env` first.
- **Switching branches overwrites ignored files that an older commit tracks.** Back up `master/config/prometheus.yml` before checking out an old commit.

## Operations

- **Edit `prometheus.yml` with `nano`.** It is a single-file bind mount and `vim` breaks it. Reload with `sudo docker kill -s HUP prometheus`, then check `curl -s localhost:9090/api/v1/targets`.
- **Removing a target:** remove it from `prometheus.yml` and stop its containers at the same time. Otherwise `up` records 0 and the monthly availability (`avg_over_time(up[30d])`) drops.
- **Alert rules** are file-provisioned and read only at startup: edit, then `sudo docker restart grafana`. To delete a rule, list its UID under `deleteRules` (see `_delete_rule.yaml`).
- **Monthly report:** POST JSON to the Cloud Run URL (no auth). Pass `summary_instances` explicitly if Prometheus no longer scrapes those hosts; otherwise the list comes from the current Prometheus targets with a `report_order` label. Always send `"shutdown_instance": true`, or the renderer VM keeps running. One run takes about 5 minutes.
