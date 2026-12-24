# Datacenter Proxy IP 60d

Datacenter-hosted proxy IPs seen in the last 60 days, with provider attribution.

| Field | Value |
| --- | --- |
| ID | `dcproxy_ip_60d_v1` |
| Formats | `csvgz`, `mmdb` |
| Update frequency | Daily |
| Full database | 1,470,008 entries, 7.15 MB as CSV and 14.3 MB as MMDB, on 2026-12-21 |
| This sample | 100 rows from the 2026-12-21 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=Datacenter+Proxy+IP+Database+evaluation&products=Datacenter+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-60d) |
| Docs | [docs.vpndetection.io/database/dcproxy-ip/dcproxy-ip-60d](https://docs.vpndetection.io/database/dcproxy-ip/dcproxy-ip-60d?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-60d) |

## Files

- [`dcproxy_ip_60d_v1.sample.csv`](dcproxy_ip_60d_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`dcproxy_ip_60d_v1.sample.csv.gz`](dcproxy_ip_60d_v1.sample.csv.gz): the same rows gzipped, as the full database ships
- [`dcproxy_ip_60d_v1.sample.mmdb`](dcproxy_ip_60d_v1.sample.mmdb): the same rows as an MMDB, to look up by IP address

## Overview

Somebody writes to ask why they were turned away in the first week of last month. The shorter files have dropped that week. This one can still say whether the address was a datacenter proxy around then, and which service sold it.

`first_seen` and `last_seen` are the two ends of what we saw, and there may be gaps between them. To find out, turn `hits_days_pct` into days. It is a share of the file's 60, so 75 means 45 days. If about that many days lie between the two dates, there were no gaps, and your answer can be plain: the address was a rented proxy on the day. If there are far more, say that it was seen as a proxy in that period, and offer them another way in.

A `first_seen` shortly after the visit doesn't clear the address. We add proxy services as we find them, and an address starts on the day we first listed it, however long it had been for rent.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `ip` | `ipaddress` | IP address a datacenter proxy service sells or runs on. | `1.0.168.65` |
| `provider` | `string` | Datacenter proxy provider's unique ID. | `floppydata` |
| `first_seen` | `date` | First time within this window this IP was seen as a datacenter proxy address. | `2026-11-13` |
| `last_seen` | `date` | Last time within this window this IP was seen as a datacenter proxy address. | `2026-12-09` |
| `hits` | `integer` | Sightings within this window: one per time it was seen as an exit, or one a day as an address of a proxy server or of a proxy company's own range. | `23` |
| `hits_days_pct` | `integer` | The highest share of this window's days, in percent, on which any one provider saw this IP. | `23` |
| `providers_num` | `integer` | Number of distinct providers attributing this IP within this window. | `1` |

### MMDB (`mmdb`)

Each record is looked up by IP address and holds:

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `provider` | `string` | Datacenter proxy provider's unique ID. | `floppydata` |
| `first_seen` | `date` | First time within this window this IP was seen as a datacenter proxy address. | `2026-11-13` |
| `last_seen` | `date` | Last time within this window this IP was seen as a datacenter proxy address. | `2026-12-09` |
| `hits` | `integer` | Sightings within this window: one per time it was seen as an exit, or one a day as an address of a proxy server or of a proxy company's own range. | `23` |
| `hits_days_pct` | `integer` | The highest share of this window's days, in percent, on which any one provider saw this IP. | `23` |
| `providers_num` | `integer` | Number of distinct providers attributing this IP within this window. | `1` |

## The full database

The full database needs a license: [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=Datacenter+Proxy+IP+Database+evaluation&products=Datacenter+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-60d) to test the whole file first. With a licensed API key:

```bash
curl -L -o dcproxy_ip_60d_v1.csv.gz "https://api.vpndetection.io/api/v1/database/download?id=dcproxy_ip_60d_v1&format=csvgz&apikey=$APIKEY"
curl -L -o dcproxy_ip_60d_v1.mmdb "https://api.vpndetection.io/api/v1/database/download?id=dcproxy_ip_60d_v1&format=mmdb&apikey=$APIKEY"
```

It's part of [Datacenter Proxy IP](https://vpndetection.io/databases/datacenter-proxy-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-60d) on vpndetection.io.

Back to [all VPNDetection sample databases](../).
