# ISP Proxy IP

ISP proxy IPs, proxy servers on address space an ISP registers or announces: every address listed in the last 90 days, with the first and last day it was listed, a confidence and provider attribution where known.

| Field | Value |
| --- | --- |
| ID | `ispproxy_ip_v1` |
| Formats | `csvgz`, `mmdb` |
| Update frequency | Daily |
| Full database | 1,279,263 entries, 3.46 MB as CSV and 58.8 KB as MMDB, on 2026-12-11 |
| This sample | 100 rows from the 2026-12-11 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=ISP+Proxy+IP+Database+evaluation&products=ISP+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ispproxy-ip) |
| Docs | [docs.vpndetection.io/database/ispproxy-ip/ispproxy-ip](https://docs.vpndetection.io/database/ispproxy-ip/ispproxy-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ispproxy-ip) |

## Files

- [`ispproxy_ip_v1.sample.csv`](ispproxy_ip_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`ispproxy_ip_v1.sample.csv.gz`](ispproxy_ip_v1.sample.csv.gz): the same rows gzipped, as the full database ships
- [`ispproxy_ip_v1.sample.mmdb`](ispproxy_ip_v1.sample.mmdb): the same rows as an MMDB, to look up by IP address

## Overview

For telling proxy traffic from a real end user when the address belongs to an internet service provider. An ISP proxy is a proxy server racked in a datacenter whose address an internet service provider registers or announces: most often a block the seller leases and an ISP routes for it, sometimes the seller's own network registered as an ISP. A check of who owns the network sees an ISP, not a host. Providers rent them one address at a time, dedicated or shared by a few customers.

The file holds every address listed at least once in the last 90 days. `first_seen` is the first day an address was listed, kept while it stays listed, and `last_seen` the last. To keep only the addresses listed now, keep the rows whose `last_seen` is the newest day in the file. `confidence` says how strongly the address is known to be an ISP proxy: `high` where a proxy service is known to sell or run it, `medium` where it runs as a proxy server that no proxy service is confirmed to sell (`provider`, where set, names the likely one), and `low` where it shares a leased block with such addresses.

An address can be in this database and in [Datacenter Proxy IP](https://docs.vpndetection.io/database/dcproxy-ip/dcproxy-ip-90d?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ispproxy-ip) at once, when a provider sells the same space as both kinds. To give ISP proxies a softer outcome than datacenter proxies, check this database first.

A row's `provider` is an empty string where the address isn't attributed to a provider yet.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `ip` | `ipaddress` | IP address an ISP proxy service sells or runs on: a proxy server in a datacenter, on address space an internet service provider registers or announces. | `1.9.162.0` |
| `provider` | `string` | ISP proxy provider's unique ID, which ispproxy_provider_v1 names, or an empty string where unattributed. | `floppydata` |
| `first_seen` | `date` | First day this IP was listed as an ISP proxy address, carried over for as long as it stays listed. | `2026-12-03` |
| `last_seen` | `date` | Last day this IP was listed as an ISP proxy address. The file holds every address listed in the last 90 days, so one earlier than the file's newest is no longer listed. | `2026-12-10` |
| `confidence` | `string` | How strongly the address is known to be an ISP proxy. | `medium` |

`confidence` is one of:

| Value | Description |
| --- | --- |
| `high` | A proxy service is known to sell or run the address. |
| `medium` | The address runs as a proxy server that no proxy service is confirmed to sell; provider, where set, names the likely one. |
| `low` | The address shares a leased block with high or medium addresses. |

### MMDB (`mmdb`)

Each record is looked up by IP address and holds:

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `provider` | `string` | ISP proxy provider's unique ID, which ispproxy_provider_v1 names, or an empty string where unattributed. | `floppydata` |
| `first_seen` | `date` | First day this IP was listed as an ISP proxy address, carried over for as long as it stays listed. | `2026-12-03` |
| `last_seen` | `date` | Last day this IP was listed as an ISP proxy address. The file holds every address listed in the last 90 days, so one earlier than the file's newest is no longer listed. | `2026-12-10` |
| `confidence` | `string` | How strongly the address is known to be an ISP proxy. | `medium` |

## The full database

The full database needs a license: [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=ISP+Proxy+IP+Database+evaluation&products=ISP+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ispproxy-ip) to test the whole file first. With a licensed API key:

```bash
curl -L -o ispproxy_ip_v1.csv.gz "https://api.vpndetection.io/api/v1/database/download?id=ispproxy_ip_v1&format=csvgz&apikey=$APIKEY"
curl -L -o ispproxy_ip_v1.mmdb "https://api.vpndetection.io/api/v1/database/download?id=ispproxy_ip_v1&format=mmdb&apikey=$APIKEY"
```

Today's sample is on [its page](https://vpndetection.io/databases/isp-proxy-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ispproxy-ip), cut from the latest build.

Back to [all VPNDetection sample databases](../).
