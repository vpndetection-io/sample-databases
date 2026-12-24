# Datacenter Proxy IP 7d

Datacenter-hosted proxy IPs seen in the last 7 days, with provider attribution.

| Field | Value |
| --- | --- |
| ID | `dcproxy_ip_7d_v1` |
| Formats | `csvgz`, `mmdb` |
| Update frequency | Daily |
| Full database | 948,506 entries, 3.11 MB as CSV and 1.97 MB as MMDB, on 2026-12-21 |
| This sample | 100 rows from the 2026-12-21 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=Datacenter+Proxy+IP+Database+evaluation&products=Datacenter+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-7d) |
| Docs | [docs.vpndetection.io/database/dcproxy-ip/dcproxy-ip-7d](https://docs.vpndetection.io/database/dcproxy-ip/dcproxy-ip-7d?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-7d) |

## Files

- [`dcproxy_ip_7d_v1.sample.csv`](dcproxy_ip_7d_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`dcproxy_ip_7d_v1.sample.csv.gz`](dcproxy_ip_7d_v1.sample.csv.gz): the same rows gzipped, as the full database ships
- [`dcproxy_ip_7d_v1.sample.mmdb`](dcproxy_ip_7d_v1.sample.mmdb): the same rows as an MMDB, to look up by IP address

## Overview

Take this file if your game server or mail server loads its blocklist at a weekly restart. Datacenter proxies stay where they are, so on the seventh day your copy still names nearly every one in use. A residential list of the same age would be missing more than a third.

Replace the old list each time instead of adding to it. An address drops out of this file a week after a proxy service gives it up, and somebody rents that server next: a developer, or the company whose office VPN runs on it. A list that only grows goes on refusing them.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `ip` | `ipaddress` | IP address a datacenter proxy service sells or runs on. | `1.10.150.113` |
| `provider` | `string` | Datacenter proxy provider's unique ID. | `floppydata` |
| `first_seen` | `date` | First time within this window this IP was seen as a datacenter proxy address. | `2026-12-14` |
| `last_seen` | `date` | Last time within this window this IP was seen as a datacenter proxy address. | `2026-12-14` |
| `hits` | `integer` | Sightings within this window: one per time it was seen as an exit, or one a day as an address of a proxy server or of a proxy company's own range. | `1` |
| `hits_days_pct` | `integer` | The highest share of this window's days, in percent, on which any one provider saw this IP. | `14` |
| `providers_num` | `integer` | Number of distinct providers attributing this IP within this window. | `1` |

### MMDB (`mmdb`)

Each record is looked up by IP address and holds:

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `provider` | `string` | Datacenter proxy provider's unique ID. | `floppydata` |
| `first_seen` | `date` | First time within this window this IP was seen as a datacenter proxy address. | `2026-12-14` |
| `last_seen` | `date` | Last time within this window this IP was seen as a datacenter proxy address. | `2026-12-14` |
| `hits` | `integer` | Sightings within this window: one per time it was seen as an exit, or one a day as an address of a proxy server or of a proxy company's own range. | `1` |
| `hits_days_pct` | `integer` | The highest share of this window's days, in percent, on which any one provider saw this IP. | `14` |
| `providers_num` | `integer` | Number of distinct providers attributing this IP within this window. | `1` |

## The full database

The full database needs a license: [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=Datacenter+Proxy+IP+Database+evaluation&products=Datacenter+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-7d) to test the whole file first. With a licensed API key:

```bash
curl -L -o dcproxy_ip_7d_v1.csv.gz "https://api.vpndetection.io/api/v1/database/download?id=dcproxy_ip_7d_v1&format=csvgz&apikey=$APIKEY"
curl -L -o dcproxy_ip_7d_v1.mmdb "https://api.vpndetection.io/api/v1/database/download?id=dcproxy_ip_7d_v1&format=mmdb&apikey=$APIKEY"
```

It's part of [Datacenter Proxy IP](https://vpndetection.io/databases/datacenter-proxy-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-7d) on vpndetection.io.

Back to [all VPNDetection sample databases](../).
