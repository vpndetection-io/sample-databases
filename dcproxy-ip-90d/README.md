# Datacenter Proxy IP 90d

Datacenter-hosted proxy IPs seen in the last 90 days, with provider attribution.

| Field | Value |
| --- | --- |
| ID | `dcproxy_ip_90d_v1` |
| Formats | `csvgz`, `mmdb` |
| Update frequency | Daily |
| Full database | 1,647,868 entries, 8.74 MB as CSV and 21.5 MB as MMDB, on 2026-12-21 |
| This sample | 100 rows from the 2026-12-21 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=Datacenter+Proxy+IP+Database+evaluation&products=Datacenter+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-90d) |
| Docs | [docs.vpndetection.io/database/dcproxy-ip/dcproxy-ip-90d](https://docs.vpndetection.io/database/dcproxy-ip/dcproxy-ip-90d?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-90d) |

## Files

- [`dcproxy_ip_90d_v1.sample.csv`](dcproxy_ip_90d_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`dcproxy_ip_90d_v1.sample.csv.gz`](dcproxy_ip_90d_v1.sample.csv.gz): the same rows gzipped, as the full database ships
- [`dcproxy_ip_90d_v1.sample.mmdb`](dcproxy_ip_90d_v1.sample.mmdb): the same rows as an MMDB, to look up by IP address

## Overview

A gate that can't call out still has to say the same as the parts of your product that ask the API. `is_dcproxy` covers the last 90 days, and so does this file.

What separates the rows is their age. Someone else may have rented a server since, and of the addresses last seen over a month ago about one in five is in [Residential Proxy IP](https://docs.vpndetection.io/database/resproxy-ip/resproxy-ip-90d?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-90d) too, where there may be a household behind it. So refuse on a recent sighting and ask about an old one:

```js title="gate.js"
// npm install mmdb-lib
import { readFileSync } from 'node:fs';
import { Reader } from 'mmdb-lib';

const open = (file) => new Reader(readFileSync(file));
const relays = open('relay_ip_v1.mmdb');
const proxies = open('dcproxy_ip_90d_v1.mmdb');

export function decide(ip) {
  if (relays.get(ip)) return 'allow';
  const proxy = proxies.get(ip);
  if (!proxy) return 'allow';
  const days = (Date.now() - Date.parse(proxy.last_seen)) / 86_400_000;
  return days > 30 ? 'ask' : 'refuse';
}
```

[Relay IP](https://docs.vpndetection.io/database/relay-ip/relay-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-90d) is an Open file, and it comes first because some of Cloudflare WARP's addresses are in the proxy file too. People who use WARP aren't trying to hide from you.

Both files are read once, when the program starts, so restart it after each download.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `ip` | `ipaddress` | IP address a datacenter proxy service sells or runs on. | `1.0.168.65` |
| `provider` | `string` | Datacenter proxy provider's unique ID. | `floppydata` |
| `first_seen` | `date` | First time within this window this IP was seen as a datacenter proxy address. | `2026-11-13` |
| `last_seen` | `date` | Last time within this window this IP was seen as a datacenter proxy address. | `2026-12-09` |
| `hits` | `integer` | Sightings within this window: one per time it was seen as an exit, or one a day as an address of a proxy server or of a proxy company's own range. | `23` |
| `hits_days_pct` | `integer` | The highest share of this window's days, in percent, on which any one provider saw this IP. | `16` |
| `providers_num` | `integer` | Number of distinct providers attributing this IP within this window. | `1` |

### MMDB (`mmdb`)

Each record is looked up by IP address and holds:

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `provider` | `string` | Datacenter proxy provider's unique ID. | `floppydata` |
| `first_seen` | `date` | First time within this window this IP was seen as a datacenter proxy address. | `2026-11-13` |
| `last_seen` | `date` | Last time within this window this IP was seen as a datacenter proxy address. | `2026-12-09` |
| `hits` | `integer` | Sightings within this window: one per time it was seen as an exit, or one a day as an address of a proxy server or of a proxy company's own range. | `23` |
| `hits_days_pct` | `integer` | The highest share of this window's days, in percent, on which any one provider saw this IP. | `16` |
| `providers_num` | `integer` | Number of distinct providers attributing this IP within this window. | `1` |

## The full database

The full database needs a license: [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=Datacenter+Proxy+IP+Database+evaluation&products=Datacenter+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-90d) to test the whole file first. With a licensed API key:

```bash
curl -L -o dcproxy_ip_90d_v1.csv.gz "https://api.vpndetection.io/api/v1/database/download?id=dcproxy_ip_90d_v1&format=csvgz&apikey=$APIKEY"
curl -L -o dcproxy_ip_90d_v1.mmdb "https://api.vpndetection.io/api/v1/database/download?id=dcproxy_ip_90d_v1&format=mmdb&apikey=$APIKEY"
```

Today's sample is on [its page](https://vpndetection.io/databases/datacenter-proxy-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=dcproxy-ip-90d), cut from the latest build.

Back to [all VPNDetection sample databases](../).
