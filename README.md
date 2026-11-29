# Monitor Manual

CodeWorks' self-hosted monitoring for GCP VMs: **Prometheus** collects host and container metrics, **Grafana** shows dashboards and sends alerts to Discord, and a **Cloud Run** service builds a monthly PDF report for customers.

> New here? Read [How it works](#how-it-works), then [Rules of thumb](#rules-of-thumb). The setup steps for each part are in that part's own README.

## Repository layout

| Path | What it is | Runs on | Setup guide |
|---|---|---|---|
| [`master/`](master/) | Prometheus, Grafana, nginx (TLS) and certbot | VM `monitor-master` | [`master/README.md`](master/README.md) |
| [`target/`](target/) | node-exporter, cAdvisor and an nginx with basic auth on `:8080` | every monitored VM | [`target/README.md`](target/README.md) |
| [`monitor-report-cloud-function/`](monitor-report-cloud-function/) | Monthly report generator (Flask) | Cloud Run `monthly-report-generator` | [`readme.md`](monitor-report-cloud-function/readme.md) |
| [`CLAUDE.md`](CLAUDE.md) | Short operating rules, for people and AI agents | – | – |

## How it works

```mermaid
flowchart LR
  subgraph T["Monitored VM (target/)"]
    NE[node-exporter] --> TN["nginx :8080<br/>basic auth"]
    CA[cAdvisor] --> TN
  end
  subgraph M["monitor-master (master/)"]
    P[Prometheus] --> G[Grafana]
    N["nginx :443<br/>monitor.codeworkstw.com"] --> G
  end
  TN -- "scrape every 5s<br/>/node/metrics, /cadvisor/metrics" --> P
  G -- alerts --> D[Discord]
  CR["Cloud Run<br/>monthly-report-generator"] -- PromQL --> P
  CR -- "creates, then deletes" --> R["temp VM<br/>monitor-report-renderer-temp"]
  R -- renders dashboard --> G
  CR -- PDFs --> GCS[("gs://cw-general/monitor-report/")]
  CR -- email --> C[Customer]
```

### 1. Metrics

- Each monitored VM runs the `target/` stack. node-exporter (host metrics) and cAdvisor (container metrics) are reachable only through nginx on `:8080`, behind basic auth.
- Prometheus on `monitor-master` scrapes two jobs every 5 s: `node-status` (`/node/metrics`) and `docker-status` (`/cadvisor/metrics`). It keeps 45 days of data on the data disk `/mnt/monitor-data`.
- **Labels on each target drive the dashboards and the report:**
  - `group`: environment, such as `prd`, `dev-01` or `local`
  - `sid`: server number within a group
  - `report_order`: if set, the host appears in the monthly report, in this order

### 2. Dashboards and alerts

- Grafana is provisioned from files under `master/config/grafana/provisioning/` (datasource, dashboards, alert rules, contact points). These files are read **only when Grafana starts**.
- Alerts go to Discord through contact points `CW_DC` and `CW_DC_PROD`.
- Grafana is served at `https://monitor.codeworkstw.com`. The certificate is renewed weekly by the `certbot` and `ssl-renew` containers.

### 3. Monthly report

1. A caller sends `POST` with a JSON body to the Cloud Run service. The service needs no auth.
2. The service builds the **maintenance summary PDF**:
   - traffic and availability for each host, from PromQL over the month
   - the alert count, from Grafana annotations
   - the operations log, from a Google Sheet tab named `維運紀錄 YYYY-MM`
3. The service creates a temp **renderer VM** from machine image `monitor-report-renderer`, in subnet `cw-default/sub-default` (`10.139.0.3`). Grafana's reporter plugin uses that VM to render the **dashboard PDF**.
4. Both PDFs are uploaded to `gs://cw-general/monitor-report/YYYY-MM/` and emailed through SMTP2Go. Secrets come from Secret Manager.
5. With `"shutdown_instance": true`, the renderer VM is deleted afterwards. One run takes about 5 minutes.

**Which hosts appear in the report:** the `summary_instances` you pass in the request. If you leave it out, the service lists the current Prometheus targets in job `node-status` that have a `report_order` label.

<details>
<summary>Example request</summary>

```bash
curl -sS --max-time 600 -X POST \
  https://monthly-report-generator-30508068041.asia-east1.run.app \
  -H 'Content-Type: application/json' -d @- <<'EOF'
{
  "dashboard_uid": "<grafana dashboard uid>",
  "year": 2026,
  "month": 11,
  "summary_instances": [
    {"name": "Prd 1 - 10.0.0.4", "source": "10.0.0.4:8080"}
  ],
  "email_receivers": ["someone@example.com"],
  "email_template_id": "<smtp2go template id>",
  "email_template_data": {"customer_name": "...", "report_name": "...", "details": ["..."]},
  "shutdown_instance": true
}
EOF
```

</details>

## Where things live

| Thing | Location |
|---|---|
| GCP project | `codeworks-457009`, region `asia-east1` |
| Monitoring host | VM `monitor-master` (`asia-east1-c`, `10.139.0.2`); repo checkout at `/opt/monitor-manual` |
| Live master config | `/opt/monitor-manual/master`, compose file `docker-compose-light.yml` |
| Prometheus and Grafana data | `/mnt/monitor-data/{prometheus,grafana}` on `monitor-master` |
| Report service | Cloud Run `monthly-report-generator`; image in Artifact Registry `asia-east1-docker.pkg.dev/codeworks-457009/monitor/` |
| Report output | `gs://cw-general/monitor-report/YYYY-MM/` |
| Secrets | the git-ignored files listed below, and Secret Manager (Grafana token, SMTP2Go key, service account) |

## Rules of thumb

- **The live config on `monitor-master` is the source of truth.** Diff it against the repo before you change anything, and commit your changes back.
- **This repo is public. Never commit secrets.** These files stay git-ignored on the host and on your machine:
  - `master/.env`: `GF_SECURITY_ADMIN_PASSWORD`
  - `master/config/prometheus.yml`: targets and basic auth (copy it from `prometheus.template.yml`)
  - `target/.htpasswd`
  - the Discord webhook URLs in `alerting/cp-*.yaml` (`url: -` in git)
- **Edit `prometheus.yml` with `nano`, not `vim`.** It is a single-file bind mount. Reload with `sudo docker kill -s HUP prometheus`; no restart is needed.
- **To add or remove a host, change Prometheus and the VM together.** If a VM stops while Prometheus still scrapes it, `up` records 0 and the monthly availability drops.
- **After editing alert rules or contact points, restart Grafana** (`sudo docker restart grafana`). To delete a rule, list its UID under `deleteRules`; removing the file is not enough.
- **Always send `"shutdown_instance": true` to the report service.** Otherwise the renderer VM keeps running and billing.

## History

### 2026-11-29: FivetotheTenth (FTT) monitoring removed

The FTT contract ended, so its VMs (`fivetothetenth-456202`) are no longer monitored.

- Removed the `target` stack from `prd-01`, `prd-02`, `prd-03`, `dev-01` and `db-01`. `monitor-master` now scrapes only itself.
- The FTT alert rules (`FTT.json`) are set to `noDataState: OK` until they are deleted.
- The monthly report used to be triggered by Timburr on the customer's `db-01`. From now on it is sent by hand.
- Git history was rewritten to remove secrets (`git filter-repo` and a force push). Re-clone, or run `git fetch && git reset --hard origin/main`. **On `monitor-master`, back up `master/config/prometheus.yml` first**: in the old history it is tracked, so a reset deletes it.

## Roadmap

Ordered by priority.

**Security**
- [ ] Run the report service with gunicorn instead of the Flask dev server, which runs with debug mode and the Werkzeug debugger on. Require IAM auth on Cloud Run.
- [ ] Rotate the Grafana admin password, the target basic auth password and the Discord webhooks. They were public in git history before 2026-11-29.
- [ ] Fix the Dependabot alerts (1 high, 4 moderate).

**Reliability**
- [ ] Trigger the monthly report from Cloud Scheduler, using OIDC to call Cloud Run, so that it no longer depends on a customer VM.
- [ ] Schedule snapshots of the `monitor-master` data disk.
- [ ] Look up the renderer VM's IP after it is created, instead of assuming `10.139.0.3`.

**Maintenance**
- [ ] Upgrade Prometheus (`v2.30.3`), node-exporter (`v1.2.2`), cAdvisor and Python 3.9 in the report service.
- [ ] Delete the FTT alert rules (`FTT.json`) and dashboards.
- [ ] Bring `monitor-report-cloud-function/readme.md` up to date: it still describes the old `GET` API and the old URL.
- [ ] Align the `monitor-master` checkout with the rewritten history (see History above).
