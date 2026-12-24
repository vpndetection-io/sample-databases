# Public Proxy IP 30d

Addresses where public proxies listened or their traffic exited in the last 30 days, each flagged entry, exit or both.

| Field | Value |
| --- | --- |
| ID | `pubproxy_ip_30d_v1` |
| Formats | `csvgz`, `mmdb` |
| Update frequency | Daily |
| Full database | 38,934 entries, 356 KB as CSV and 3.58 MB as MMDB, on 2026-12-22 |
| This sample | 100 rows from the 2026-12-22 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=Public+Proxy+IP+Database+evaluation&products=Public+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=pubproxy-ip-30d) |
| Docs | [docs.vpndetection.io/database/pubproxy-ip/pubproxy-ip-30d](https://docs.vpndetection.io/database/pubproxy-ip/pubproxy-ip-30d?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=pubproxy-ip-30d) |

## Files

- [`pubproxy_ip_30d_v1.sample.csv`](pubproxy_ip_30d_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`pubproxy_ip_30d_v1.sample.csv.gz`](pubproxy_ip_30d_v1.sample.csv.gz): the same rows gzipped, as the full database ships
- [`pubproxy_ip_30d_v1.sample.mmdb`](pubproxy_ip_30d_v1.sample.mmdb): the same rows as an MMDB, to look up by IP address

## Overview

Look for your own addresses in here. A row with `entry` set to `true` in one of your ranges is a machine of yours that anyone on the internet can send traffic through, perhaps a forgotten test server or one that has been broken into. Everything done through it is done in your name.

Put your ranges in a file, one CIDR a line, and search with `grepcidr` (`apt install grepcidr`):

```bash
gunzip -c pubproxy_ip_30d_v1.csv.gz | awk -F, '$3 == "true"' | grepcidr -f my-ranges.txt
```

No output means that none of your addresses was seen open. When there is a row, `protocols` and `num_ports` tell you what to look for on the machine. Be careful if you split the line on commas, since `protocols` can hold several values in quotes, as in `"http,https"`.

Run it every month. A machine that is only switched on now and then may be missing from a shorter list.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `ip` | `ipaddress` | IP address a public proxy listened on, or sent its traffic out from, within the last 30 days. | `1.0.149.25` |
| `exit` | `boolean` | Whether a public proxy's traffic left from this address within the last 30 days: the address a request through the proxy arrives from. | `true` |
| `entry` | `boolean` | Whether a public proxy listened on this address within the last 30 days. | `true` |
| `protocols` | `string` | Comma-joined protocols of the proxies listening on or leaving from this address; empty when only the address is known. Values are listed below. | `http,https` |
| `num_ports` | `integer` | Number of distinct ports a public proxy listened on at this address; 0 when it is only an exit, or its port is not known. | `1` |
| `num_proxies` | `integer` | Number of distinct public proxies whose traffic left from this address; 0 when it is only an entry. | `2` |
| `country` | `string` | ISO 3166-1 alpha-2 country code of the IP address. | `TH` |
| `last_seen` | `date` | Last time within the last 30 days this address was seen at either end of a public proxy. | `2026-12-06` |
| `last_usable` | `date` | Last time within the last 30 days a request through a public proxy was answered with this address at either end; empty when none was. | `2026-11-30` |

`protocols` is one of:

| Value | Description |
| --- | --- |
| `http` | An HTTP proxy that forwards plain HTTP requests. |
| `https` | An HTTP proxy that also tunnels HTTPS connections (CONNECT). |
| `socks4` | A SOCKS4 proxy. |
| `socks5` | A SOCKS5 proxy. |

### MMDB (`mmdb`)

Each record is looked up by IP address and holds:

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `exit` | `boolean` | Whether a public proxy's traffic left from this address within the last 30 days: the address a request through the proxy arrives from ("true" or "false"). | `true` |
| `entry` | `boolean` | Whether a public proxy listened on this address within the last 30 days ("true" or "false"). | `true` |
| `protocols` | `string` | Comma-joined protocols of the proxies listening on or leaving from this address; empty when only the address is known. Values are listed below. | `http,https` |
| `num_ports` | `integer` | Number of distinct ports a public proxy listened on at this address; 0 when it is only an exit, or its port is not known. | `1` |
| `num_proxies` | `integer` | Number of distinct public proxies whose traffic left from this address; 0 when it is only an entry. | `2` |
| `country` | `string` | ISO 3166-1 alpha-2 country code of the IP address. | `TH` |
| `last_seen` | `date` | Last time within the last 30 days this address was seen at either end of a public proxy. | `2026-12-06` |
| `last_usable` | `date` | Last time within the last 30 days a request through a public proxy was answered with this address at either end; empty when none was. | `2026-11-30` |

## The full database

The full database needs a license: [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=Public+Proxy+IP+Database+evaluation&products=Public+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=pubproxy-ip-30d) to test the whole file first. With a licensed API key:

```bash
curl -L -o pubproxy_ip_30d_v1.csv.gz "https://api.vpndetection.io/api/v1/database/download?id=pubproxy_ip_30d_v1&format=csvgz&apikey=$APIKEY"
curl -L -o pubproxy_ip_30d_v1.mmdb "https://api.vpndetection.io/api/v1/database/download?id=pubproxy_ip_30d_v1&format=mmdb&apikey=$APIKEY"
```

It's part of [Public Proxy IP](https://vpndetection.io/databases/public-proxy-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=pubproxy-ip-30d) on vpndetection.io.

Back to [all VPNDetection sample databases](../).
