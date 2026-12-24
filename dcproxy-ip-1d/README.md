# Datacenter Proxy IP 1d

Datacenter-hosted proxy IPs seen in the last 24 hours, with provider attribution.

| Field | Value |
| --- | --- |
| ID | `dcproxy_ip_1d_v1` |
| Formats | `csvgz`, `mmdb` |
| Update frequency | Daily |
| Full database | 823,998 entries, 2.24 MB as CSV and 492 KB as MMDB, on 2026-12-21 |
| This sample | 100 rows from the 2026-12-21 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=Datacenter+Proxy+IP+Database+evaluation&products=Datacenter+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-1d) |
| Docs | [docs.vpndetection.io/database/dcproxy-ip/dcproxy-ip-1d](https://docs.vpndetection.io/database/dcproxy-ip/dcproxy-ip-1d?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-1d) |

## Files

- [`dcproxy_ip_1d_v1.sample.csv`](dcproxy_ip_1d_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`dcproxy_ip_1d_v1.sample.csv.gz`](dcproxy_ip_1d_v1.sample.csv.gz): the same rows gzipped, as the full database ships
- [`dcproxy_ip_1d_v1.sample.mmdb`](dcproxy_ip_1d_v1.sample.mmdb): the same rows as an MMDB, to look up by IP address

## Overview

Nobody lives at a datacenter address. A visitor who arrives from one of these rented a proxy to do it, so of all the proxy files this is the one you can refuse on with the clearest conscience. Do it early, before a request has cost you anything: [nginx](https://docs.vpndetection.io/integrations/nginx?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-1d) and [Apache](https://docs.vpndetection.io/integrations/apache?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-1d) can both look a visitor up in the MMDB before your application hears of them. Only at a login or a payment, where the visitor may be a customer of yours all the same, [ask or hold](https://docs.vpndetection.io/guides?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-1d) instead.

A single day leaves out less here than it does with home lines. About half of the addresses in the [90 day file](https://docs.vpndetection.io/database/dcproxy-ip/dcproxy-ip-90d?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-1d) are in this one too, and nearly every address on one day's list is there again on the next. So a refusal on this file catches most of what is running now and seldom hits a server that has changed hands. [The longer windows](https://docs.vpndetection.io/database?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-1d#which-window-to-take) are mostly for looking back.

About half of these addresses are in [ISP Proxy IP](https://docs.vpndetection.io/database/ispproxy-ip/ispproxy-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-1d) as well, where a server's address looks like a home provider's. If your rule for ISP proxies is to ask for more, check that file first, or this one will have refused them already.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `ip` | `ipaddress` | IP address a datacenter proxy service sells or runs on. | `1.161.118.59` |
| `provider` | `string` | Datacenter proxy provider's unique ID. | `dataimpulse` |
| `first_seen` | `date` | First time within this window this IP was seen as a datacenter proxy address. | `2026-12-20` |
| `last_seen` | `date` | Last time within this window this IP was seen as a datacenter proxy address. | `2026-12-20` |
| `hits` | `integer` | Sightings within this window: one per time it was seen as an exit, or one a day as an address of a proxy server or of a proxy company's own range. | `1` |
| `hits_days_pct` | `integer` | The highest share of this window's days, in percent, on which any one provider saw this IP. | `100` |
| `providers_num` | `integer` | Number of distinct providers attributing this IP within this window. | `1` |

### MMDB (`mmdb`)

Each record is looked up by IP address and holds:

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `provider` | `string` | Datacenter proxy provider's unique ID. | `dataimpulse` |
| `first_seen` | `date` | First time within this window this IP was seen as a datacenter proxy address. | `2026-12-20` |
| `last_seen` | `date` | Last time within this window this IP was seen as a datacenter proxy address. | `2026-12-20` |
| `hits` | `integer` | Sightings within this window: one per time it was seen as an exit, or one a day as an address of a proxy server or of a proxy company's own range. | `1` |
| `hits_days_pct` | `integer` | The highest share of this window's days, in percent, on which any one provider saw this IP. | `100` |
| `providers_num` | `integer` | Number of distinct providers attributing this IP within this window. | `1` |

## The full database

The full database needs a license: [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=Datacenter+Proxy+IP+Database+evaluation&products=Datacenter+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-1d) to test the whole file first. With a licensed API key:

```bash
curl -L -o dcproxy_ip_1d_v1.csv.gz "https://api.vpndetection.io/api/v1/database/download?id=dcproxy_ip_1d_v1&format=csvgz&apikey=$APIKEY"
curl -L -o dcproxy_ip_1d_v1.mmdb "https://api.vpndetection.io/api/v1/database/download?id=dcproxy_ip_1d_v1&format=mmdb&apikey=$APIKEY"
```

It's part of [Datacenter Proxy IP](https://vpndetection.io/databases/datacenter-proxy-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-1d) on vpndetection.io.

Back to [all VPNDetection sample databases](../).
