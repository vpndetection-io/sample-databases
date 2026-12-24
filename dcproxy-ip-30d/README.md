# Datacenter Proxy IP 30d

Datacenter-hosted proxy IPs seen in the last 30 days, with provider attribution.

| Field | Value |
| --- | --- |
| ID | `dcproxy_ip_30d_v1` |
| Formats | `csvgz`, `mmdb` |
| Update frequency | Daily |
| Full database | 1,187,230 entries, 4.96 MB as CSV and 7.82 MB as MMDB, on 2026-12-21 |
| This sample | 100 rows from the 2026-12-21 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=Datacenter+Proxy+IP+Database+evaluation&products=Datacenter+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-30d) |
| Docs | [docs.vpndetection.io/database/dcproxy-ip/dcproxy-ip-30d](https://docs.vpndetection.io/database/dcproxy-ip/dcproxy-ip-30d?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-30d) |

## Files

- [`dcproxy_ip_30d_v1.sample.csv`](dcproxy_ip_30d_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`dcproxy_ip_30d_v1.sample.csv.gz`](dcproxy_ip_30d_v1.sample.csv.gz): the same rows gzipped, as the full database ships
- [`dcproxy_ip_30d_v1.sample.mmdb`](dcproxy_ip_30d_v1.sample.mmdb): the same rows as an MMDB, to look up by IP address

## Overview

Most of this gets counted by the month: the API traffic, the refunds, the bill for bandwidth. Match last month's requests against this file, add up what the matches cost you, and you have the number that decides whether a rule is worth having.

Then see how firm the rule can be. More than half of the addresses were proxies on nearly every day of the month, with a `hits_days_pct` close to 100, and those you can refuse. Around one in six was seen on one day alone and shows a 3, so ask those for more instead.

`providers_num` above 1 means that several services sell the address. `provider` names the one that had it on the most days, so don't blame that service alone.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `ip` | `ipaddress` | IP address a datacenter proxy service sells or runs on. | `1.0.168.65` |
| `provider` | `string` | Datacenter proxy provider's unique ID. | `floppydata` |
| `first_seen` | `date` | First time within this window this IP was seen as a datacenter proxy address. | `2026-11-23` |
| `last_seen` | `date` | Last time within this window this IP was seen as a datacenter proxy address. | `2026-12-09` |
| `hits` | `integer` | Sightings within this window: one per time it was seen as an exit, or one a day as an address of a proxy server or of a proxy company's own range. | `10` |
| `hits_days_pct` | `integer` | The highest share of this window's days, in percent, on which any one provider saw this IP. | `27` |
| `providers_num` | `integer` | Number of distinct providers attributing this IP within this window. | `1` |

### MMDB (`mmdb`)

Each record is looked up by IP address and holds:

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `provider` | `string` | Datacenter proxy provider's unique ID. | `floppydata` |
| `first_seen` | `date` | First time within this window this IP was seen as a datacenter proxy address. | `2026-11-23` |
| `last_seen` | `date` | Last time within this window this IP was seen as a datacenter proxy address. | `2026-12-09` |
| `hits` | `integer` | Sightings within this window: one per time it was seen as an exit, or one a day as an address of a proxy server or of a proxy company's own range. | `10` |
| `hits_days_pct` | `integer` | The highest share of this window's days, in percent, on which any one provider saw this IP. | `27` |
| `providers_num` | `integer` | Number of distinct providers attributing this IP within this window. | `1` |

## The full database

The full database needs a license: [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=Datacenter+Proxy+IP+Database+evaluation&products=Datacenter+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-30d) to test the whole file first. With a licensed API key:

```bash
curl -L -o dcproxy_ip_30d_v1.csv.gz "https://api.vpndetection.io/api/v1/database/download?id=dcproxy_ip_30d_v1&format=csvgz&apikey=$APIKEY"
curl -L -o dcproxy_ip_30d_v1.mmdb "https://api.vpndetection.io/api/v1/database/download?id=dcproxy_ip_30d_v1&format=mmdb&apikey=$APIKEY"
```

It's part of [Datacenter Proxy IP](https://vpndetection.io/databases/datacenter-proxy-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-30d) on vpndetection.io.

Back to [all VPNDetection sample databases](../).
