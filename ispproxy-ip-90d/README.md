# ISP Proxy IP 90d

ISP proxy IPs, proxy servers on address space an ISP registers or announces, seen in the last 90 days, with provider attribution where known.

| Field | Value |
| --- | --- |
| ID | `ispproxy_ip_90d_v1` |
| Formats | `csvgz`, `mmdb` |
| Update frequency | Daily |
| Full database | 1,153,535 entries, 3.12 MB as CSV and 44.7 KB as MMDB, on 2026-12-04 |
| This sample | 100 rows from the 2026-12-04 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=ISP+Proxy+IP+Database+evaluation&products=ISP+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ispproxy-ip-90d) |
| Docs | [docs.vpndetection.io/database/ispproxy-ip/ispproxy-ip-90d](https://docs.vpndetection.io/database/ispproxy-ip/ispproxy-ip-90d?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ispproxy-ip-90d) |

## Files

- [`ispproxy_ip_90d_v1.sample.csv`](ispproxy_ip_90d_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`ispproxy_ip_90d_v1.sample.csv.gz`](ispproxy_ip_90d_v1.sample.csv.gz): the same rows gzipped, as the full database ships
- [`ispproxy_ip_90d_v1.sample.mmdb`](ispproxy_ip_90d_v1.sample.mmdb): the same rows as an MMDB, to look up by IP address

## Overview

For telling proxy traffic from a real end user when the address belongs to an internet service provider. An ISP proxy is a proxy server racked in a datacenter whose address an internet service provider registers or announces: most often a block the seller leases and an ISP routes for it, sometimes the seller's own network registered as an ISP. A check of who owns the network sees an ISP, not a host. Providers rent them one address at a time, dedicated or shared by a few customers.

An address can be in this database and in [Datacenter Proxy IP](https://docs.vpndetection.io/database/dcproxy-ip/dcproxy-ip-90d?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ispproxy-ip-90d) at once, when a provider sells the same space as both kinds. To give ISP proxies a softer outcome than datacenter proxies, check this database first.

A row's `provider` is an empty string where the address isn't attributed to a provider yet.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `ip` | `ipaddress` | IP address an ISP proxy service sells or runs on: a proxy server on address space registered or routed as an internet service provider's. | `1.9.162.0` |
| `provider` | `string` | ISP proxy provider's unique ID, or an empty string where unattributed. | `floppydata` |
| `first_seen` | `date` | First day within this window this IP was seen as an ISP proxy address. | `2026-12-03` |
| `last_seen` | `date` | Last day within this window this IP was seen as an ISP proxy address. | `2026-12-03` |
| `hits` | `integer` | Days within this window this IP was seen as an ISP proxy address. | `1` |
| `hits_days_pct` | `integer` | The highest share of this window's days, in percent, on which any one provider was seen on this IP. | `1` |
| `providers_num` | `integer` | Number of distinct providers attributing this IP within this window, an unattributed sighting counted as one. | `1` |

### MMDB (`mmdb`)

Each record is looked up by IP address and holds:

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `provider` | `string` | ISP proxy provider's unique ID, or an empty string where unattributed. | `floppydata` |
| `first_seen` | `date` | First day within this window this IP was seen as an ISP proxy address. | `2026-12-03` |
| `last_seen` | `date` | Last day within this window this IP was seen as an ISP proxy address. | `2026-12-03` |
| `hits` | `integer` | Days within this window this IP was seen as an ISP proxy address. | `1` |
| `hits_days_pct` | `integer` | The highest share of this window's days, in percent, on which any one provider was seen on this IP. | `1` |
| `providers_num` | `integer` | Number of distinct providers attributing this IP within this window, an unattributed sighting counted as one. | `1` |

## The full database

The full database needs a license: [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=ISP+Proxy+IP+Database+evaluation&products=ISP+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ispproxy-ip-90d) to test the whole file first. With a licensed API key:

```bash
curl -L -o ispproxy_ip_90d_v1.csv.gz "https://api.vpndetection.io/api/v1/database/download?id=ispproxy_ip_90d_v1&format=csvgz&apikey=$APIKEY"
curl -L -o ispproxy_ip_90d_v1.mmdb "https://api.vpndetection.io/api/v1/database/download?id=ispproxy_ip_90d_v1&format=mmdb&apikey=$APIKEY"
```

Today's sample is on [its page](https://vpndetection.io/databases/isp-proxy-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ispproxy-ip-90d), cut from the latest build.

Back to [all VPNDetection sample databases](../).
