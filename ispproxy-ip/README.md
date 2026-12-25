# ISP Proxy IP

ISP proxy IPs, proxy servers on address space an ISP registers or announces: every address listed in the last 90 days, with the first and last day it was listed, a confidence and provider attribution where known.

| Field | Value |
| --- | --- |
| ID | `ispproxy_ip_v1` |
| Formats | `csvgz`, `mmdb` |
| Update frequency | Daily |
| Full database | 1,605,163 entries, 4.32 MB as CSV and 83.1 KB as MMDB, on 2026-12-25 |
| This sample | 100 rows from the 2026-12-25 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=ISP+Proxy+IP+Database+evaluation&products=ISP+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ispproxy-ip) |
| Docs | [docs.vpndetection.io/database/ispproxy-ip/ispproxy-ip](https://docs.vpndetection.io/database/ispproxy-ip/ispproxy-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ispproxy-ip) |

## Files

- [`ispproxy_ip_v1.sample.csv`](ispproxy_ip_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`ispproxy_ip_v1.sample.csv.gz`](ispproxy_ip_v1.sample.csv.gz): the same rows gzipped, as the full database ships
- [`ispproxy_ip_v1.sample.mmdb`](ispproxy_ip_v1.sample.mmdb): the same rows as an MMDB, to look up by IP address

## Overview

This is the proxy that passes the usual test. It is a server in a datacenter, but its address is one that an internet provider registers or announces, so a rule that reads the network's type hears *an ISP* and lets it in. Sellers rent such addresses one at a time, to one customer or shared between a few, for work that has to look like one steady home user: buying up sneakers, for example, or running accounts that mustn't be linked to each other.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `ip` | `ipaddress` | IP address an ISP proxy service sells or runs on: a proxy server in a datacenter, on address space an internet service provider registers or announces. | `1.9.162.0` |
| `provider` | `string` | ISP proxy provider's unique ID, which ispproxy_provider_v1 names, or an empty string where unattributed. Below high confidence it names the likely provider. | `floppydata` |
| `first_seen` | `date` | First day this IP was listed as an ISP proxy address, carried over for as long as it stays listed. | `2026-12-03` |
| `last_seen` | `date` | Last day this IP was listed as an ISP proxy address. The file holds every address listed in the last 90 days, so one earlier than the file's newest is no longer listed. | `2026-12-24` |
| `confidence` | `string` | How sure we are that the address is an ISP proxy. | `medium` |

`confidence` is one of:

| Value | Description |
| --- | --- |
| `high` | We are sure the address is an ISP proxy. |
| `medium` | The address is likely an ISP proxy, less certainly than a high one. |
| `low` | The address may be an ISP proxy, on evidence too weak to block it on alone. |

### MMDB (`mmdb`)

Each record is looked up by IP address and holds:

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `provider` | `string` | ISP proxy provider's unique ID, which ispproxy_provider_v1 names, or an empty string where unattributed. Below high confidence it names the likely provider. | `floppydata` |
| `first_seen` | `date` | First day this IP was listed as an ISP proxy address, carried over for as long as it stays listed. | `2026-12-03` |
| `last_seen` | `date` | Last day this IP was listed as an ISP proxy address. The file holds every address listed in the last 90 days, so one earlier than the file's newest is no longer listed. | `2026-12-24` |
| `confidence` | `string` | How sure we are that the address is an ISP proxy. | `medium` |

## The full database

The full database needs a license: [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=ISP+Proxy+IP+Database+evaluation&products=ISP+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ispproxy-ip) to test the whole file first. With a licensed API key:

```bash
curl -L -o ispproxy_ip_v1.csv.gz "https://api.vpndetection.io/api/v1/database/download?id=ispproxy_ip_v1&format=csvgz&apikey=$APIKEY"
curl -L -o ispproxy_ip_v1.mmdb "https://api.vpndetection.io/api/v1/database/download?id=ispproxy_ip_v1&format=mmdb&apikey=$APIKEY"
```

Today's sample is on [its page](https://vpndetection.io/databases/isp-proxy-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ispproxy-ip), cut from the latest build.

Back to [all VPNDetection sample databases](../).
