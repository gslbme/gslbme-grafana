# gslbme-grafana

Two [Grafana](https://grafana.com/) dashboards for [GSLB.me](https://www.gslb.me), built on the Prometheus metrics of the
[GSLB.me REST API 3.0](https://docs.gslb.me/api-v3/prometheus/).

| Dashboard | What it shows | API endpoint |
|---|---|---|
| **[Zones](dashboards/gslbme-zones.json)** | DNS queries by zone, record and record type | `/3.0/prometheus/zones` |
| **[Geohosts](dashboards/gslbme-geohosts.json)** | Requests, load balancing across targets, client countries, ISPs and ASNs, DNS firewall | `/3.0/prometheus/geohosts` |

There is no exporter to install. Prometheus reads the API directly, and Grafana reads Prometheus:

```mermaid
flowchart LR
  A["GSLB.me API 3.0<br/>api.gslb.me"] -- "HTTPS, Basic auth<br/>every 5 minutes" --> P[Prometheus]
  P -- PromQL --> G["Grafana<br/>Zones · Geohosts"]
```

![Zones dashboard with sample data](docs/images/zones.png)

*The screenshots show generated sample data.*

## Contents

- [Quick start with Docker](#quick-start-with-docker)
- [Use your own Prometheus and Grafana](#use-your-own-prometheus-and-grafana)
- [The dashboards](#the-dashboards)
- [How to read the numbers](#how-to-read-the-numbers)
- [More than one GSLB.me account](#more-than-one-gslbme-account)
- [Metrics reference](#metrics-reference)
- [Troubleshooting](#troubleshooting)

## Quick start with Docker

You need Docker with Compose, and a GSLB.me username with its API password.

```bash
git clone https://github.com/gslbme/gslbme-grafana.git
cd gslbme-grafana

# 1. Set your GSLB.me username (it appears twice in the file)
sed -i.bak 's/you@example.com/YOUR_USERNAME/' prometheus/prometheus.yml

# 2. Save your API password (this file is ignored by git)
printf '%s' 'YOUR_API_PASSWORD' > prometheus/gslbme.password

# 3. Start Prometheus and Grafana
docker compose up -d
```

Open <http://localhost:3000>, sign in as `admin` / `admin`, and look in the **GSLB.me** folder. To start with a
different password, set `GRAFANA_ADMIN_PASSWORD` before the first start. Both ports listen on localhost only.

The first scrape happens within 5 minutes. Rates and totals need two scrapes, so **allow about 10 minutes** before the
charts fill in.

> The Prometheus container runs as an unprivileged user and must be able to read `prometheus/gslbme.password`. If you
> restrict the file's permissions, keep it readable for that user.

## Use your own Prometheus and Grafana

### 1. Check your credentials

```bash
curl -u 'YOUR_USERNAME' https://api.gslb.me/3.0/prometheus/zones
```

You should get lines that start with `gslbme_zone_`. This call counts towards the rate limit, so a second call to the
same endpoint within 5 minutes returns HTTP 429.

### 2. Add the scrape jobs

Copy both jobs from [`prometheus/prometheus.yml`](prometheus/prometheus.yml) into the `scrape_configs` section of your
configuration:

```yaml
scrape_configs:
  - job_name: gslbme-zones
    scheme: https
    metrics_path: /3.0/prometheus/zones
    scrape_interval: 5m
    scrape_timeout: 60s
    basic_auth:
      username: "YOUR_USERNAME"
      password_file: /etc/prometheus/gslbme.password
    static_configs:
      - targets: ["api.gslb.me"]

  - job_name: gslbme-geohosts
    scheme: https
    metrics_path: /3.0/prometheus/geohosts
    scrape_interval: 5m
    scrape_timeout: 60s
    basic_auth:
      username: "YOUR_USERNAME"
      password_file: /etc/prometheus/gslbme.password
    static_configs:
      - targets: ["api.gslb.me"]
```

> [!IMPORTANT]
> Keep `scrape_interval` at **5m or more**. The API accepts one call per username every 300 seconds on each endpoint.
> The two endpoints are counted separately, so both jobs can use the same username. Two Prometheus servers cannot:
> they would take turns getting HTTP 429.

Reload Prometheus and check that both jobs are **UP** on its Targets page.

### 3. Import the dashboards

In Grafana, open **Dashboards → New → Import** and upload
[`gslbme-zones.json`](dashboards/gslbme-zones.json), then [`gslbme-geohosts.json`](dashboards/gslbme-geohosts.json).
Choose your Prometheus in the **Data source** menu at the top of each dashboard.

To provision them from files instead, copy `dashboards/` to your Grafana server and adapt
[`grafana/provisioning/dashboards/gslbme.yml`](grafana/provisioning/dashboards/gslbme.yml).

### Versions

| | Tested with | Needs |
|---|---|---|
| Grafana | 11.6.0 and 13.4.0 | |
| Prometheus | 3.0.0 | 2.33 or later, for the `@ end()` modifier |

## The dashboards

Each dashboard links to the other and keeps the time range. Click a zone or geohost in its table to filter on it.

### Zones

Filters: job, zone, record type.

- **Overview**: zones, disabled zones, records, queries in the time range, current rate, busiest zone, data age.
- **Traffic**: query rate by zone and by record type.
- **Zones and records**: status and traffic of every zone, the top 10 records, and a searchable table of records.
- **Scrape health**: whether each scrape worked, how long it took and how many samples it returned.

### Geohosts

Filters: job, geohost.

- **Overview**: geohosts, disabled geohosts, targets, geohosts with a DNS firewall, requests, rate, firewall matches, data age.
- **Traffic**: request rate by geohost, and requests next to responses.
- **Load balancing**: responses by target over time, and each target's share. Select one geohost to check its algorithm
  or to see a failover.
- **Clients**: a world map, plus top countries, ISPs and ASNs.
- **DNS firewall**: matches by list, subnet, reputation and country. It shows "No matches" when no firewall is in use.
- **Scrape health**: the same panels as in Zones.

![Geohosts dashboard: traffic and load balancing, with sample data](docs/images/geohosts-traffic.png)

![Geohosts dashboard: clients and DNS firewall, with sample data](docs/images/geohosts-clients.png)

The map's background tiles come from the internet (Grafana's default basemap). Without internet access the browser still
shows country outlines, which Grafana serves itself.

## How to read the numbers

- **Rates are averages over at least 20 minutes.** With one sample every 5 minutes, a shorter window would be noisy.
  Short spikes look lower and wider than they were.
- **Use a time range of 30 minutes or more.** Totals need at least two scrapes inside the range.
- **Totals are estimates.** They use the PromQL function `increase()`, which extrapolates to the edges of the time range, so
  they can differ slightly from the counters in the API.
- **Status can lag.** After a failed scrape, the last known values stay visible for up to 15 minutes. "Data age" turns
  orange after 11 minutes and red after 16.
- **Records and targets appear after their first query.** The API does not list a record or target with no traffic, and
  what it received before its first scrape is not in the totals for a time range.
- **ISP and ASN charts are partial.** The API returns only the top entries for each geohost, 50 by default.
- **Target health is not included.** The metrics count the responses sent for each target. They do not say whether a
  target is up.

### Writing your own queries

Prometheus drops a series from plain queries 5 minutes after its last sample, which is also the scrape interval. Always
use a range function:

```promql
# Queries per second, by zone
sum by (zone) (rate(gslbme_zone_record_queries_total[20m]))

# Requests by country in the last day
sum by (country) (increase(gslbme_geohost_country_requests_total[1d]))

# Current state of each geohost
last_over_time(gslbme_geohost_active[15m])
```

For zone traffic, prefer `gslbme_zone_record_queries_total` to `gslbme_zone_queries_total`, as these dashboards do. The
zone total is the sum of the zone's current records, so it goes down when a record is deleted. Prometheus reads that as a
counter reset, and `rate()` and `increase()` then show a large false spike.

## More than one GSLB.me account

Add a pair of jobs for each account, with different job names:

```yaml
  - job_name: gslbme-zones-customer-a
    # same settings, with this account's username and password_file
```

The **Job** filter then selects one account or shows all of them together.

## Metrics reference

Counters keep growing until they are reset. Prometheus also adds the labels `job` and `instance`.

### Zones: `/3.0/prometheus/zones`

| Metric | Type | Labels | Meaning |
|---|---|---|---|
| `gslbme_zone_active` | gauge | `zone` | 1 if the zone is active, 0 if disabled |
| `gslbme_zone_records` | gauge | `zone` | Records (rrsets) configured |
| `gslbme_zone_queries_total` | counter | `zone` | Queries answered, sum of the current records |
| `gslbme_zone_record_queries_total` | counter | `zone`, `record`, `type` | Queries answered, by record name and type |
| `gslbme_exporter_zones` | gauge | | Zones exported |

### Geohosts: `/3.0/prometheus/geohosts`

| Metric | Type | Labels | Meaning |
|---|---|---|---|
| `gslbme_geohost_active` | gauge | `geohost` | 1 if the geohost is active, 0 if disabled |
| `gslbme_geohost_targets` | gauge | `geohost` | Targets configured |
| `gslbme_geohost_dns_firewall_active` | gauge | `geohost` | 1 if a DNS firewall policy is bound |
| `gslbme_geohost_requests_total` | counter | `geohost` | Requests received |
| `gslbme_geohost_responses_total` | counter | `geohost` | Responses sent |
| `gslbme_geohost_target_responses_total` | counter | `geohost`, `target`, `alias` | Responses sent, by returned target |
| `gslbme_geohost_country_requests_total` | counter | `geohost`, `country_code`, `country` | Requests, by client country |
| `gslbme_geohost_asn_requests_total` | counter | `geohost`, `asn`, `isp` | Requests, by client ASN (top entries) |
| `gslbme_geohost_isp_requests_total` | counter | `geohost`, `isp` | Requests, by client ISP (top entries) |
| `gslbme_geohost_firewall_list_matches_total` | counter | `geohost`, `list_type`, `list`, `subnet` | Firewall matches, by list and subnet |
| `gslbme_geohost_firewall_reputation_matches_total` | counter | `geohost`, `reputation`, `country_code`, `country` | Firewall matches, by client reputation and country |
| `gslbme_exporter_geohosts` | gauge | | Geohosts exported |

Both endpoints also return `gslbme_exporter_duration_seconds`, the time the API spent collecting the metrics.

## Troubleshooting

The Prometheus **Targets** page (`http://localhost:9090/targets` with the quick start) shows the error of the last scrape.

| What you see | Cause and fix |
|---|---|
| `401 Unauthorized` | Wrong username or password. Check the file named in `password_file`. A failed login does not use up your call. |
| `429 Too Many Requests` | Something else called the endpoint in the last 300 seconds: a manual `curl`, a second Prometheus, or a `scrape_interval` below 5m. |
| `503 Service Unavailable` | The API could not read its statistics. The call is not counted, and the next scrape tries again. |
| Permission denied on the password file | Prometheus cannot read `password_file`. Fix its owner or permissions. |
| Empty menus, or "No data" everywhere | Check the **Data source** menu, then that both jobs are UP. After a new installation, wait 10 minutes. |
| Counts are shown but rates are empty | There is only one scrape so far. Wait for the next one. |
| Gaps or dips after a failed scrape | Missed samples lower the 20-minute average for a while. "Scrape result" shows when it happened. |

## Repository layout

```
dashboards/              the two dashboards, ready to import
prometheus/              scrape configuration
grafana/provisioning/    data source and dashboard provisioning for the quick start
docker-compose.yml       Prometheus and Grafana for the quick start
docs/images/             screenshots
```

## License

Apache License, Version 2.0 — see [LICENSE.md](/LICENSE.md)
