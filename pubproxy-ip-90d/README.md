# Public Proxy IP 90d

Addresses where public proxies listened or their traffic exited in the last 90 days, each flagged entry, exit or both.

| Field | Value |
| --- | --- |
| ID | `pubproxy_ip_90d_v1` |
| Formats | `csvgz`, `mmdb` |
| Update frequency | Daily |
| Full database | 59,867 entries, 582 KB as CSV and 6.10 MB as MMDB, on 2026-12-22 |
| This sample | 100 rows from the 2026-12-22 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=Public+Proxy+IP+Database+evaluation&products=Public+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=pubproxy-ip-90d) |
| Docs | [docs.vpndetection.io/database/pubproxy-ip/pubproxy-ip-90d](https://docs.vpndetection.io/database/pubproxy-ip/pubproxy-ip-90d?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=pubproxy-ip-90d) |

## Files

- [`pubproxy_ip_90d_v1.sample.csv`](pubproxy_ip_90d_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`pubproxy_ip_90d_v1.sample.csv.gz`](pubproxy_ip_90d_v1.sample.csv.gz): the same rows gzipped, as the full database ships
- [`pubproxy_ip_90d_v1.sample.mmdb`](pubproxy_ip_90d_v1.sample.mmdb): the same rows as an MMDB, to look up by IP address

## Overview

The API says `is_pubproxy` of an address for 90 days after a public proxy last listened there or sent from there, and these are those addresses. To reach the same answer on your own server, count both kinds of row. One that is only an `entry` is a match too.

Agreeing with the API is one thing and refusing somebody at a sign-up is another. Three months is a long memory for a proxy that may have been open for an afternoon, and about a quarter of the exits here are on phone networks, where the next person with the address is a stranger. The file has the date that the flag leaves out, so refuse on a `last_seen` within the week, and give anything older a question.

Some older rows have a `num_ports` of 0 and no `protocols`. A public proxy ran at that address, but its port isn't known.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `ip` | `ipaddress` | IP address a public proxy listened on, or sent its traffic out from, within the last 90 days. | `1.0.149.25` |
| `exit` | `boolean` | Whether a public proxy's traffic left from this address within the last 90 days: the address a request through the proxy arrives from. | `true` |
| `entry` | `boolean` | Whether a public proxy listened on this address within the last 90 days. | `true` |
| `protocols` | `string` | Comma-joined protocols of the proxies listening on or leaving from this address; empty when only the address is known. Values are listed below. | `http,https` |
| `num_ports` | `integer` | Number of distinct ports a public proxy listened on at this address; 0 when it is only an exit, or its port is not known. | `1` |
| `num_proxies` | `integer` | Number of distinct public proxies whose traffic left from this address; 0 when it is only an entry. | `2` |
| `country` | `string` | ISO 3166-1 alpha-2 country code of the IP address. | `TH` |
| `last_seen` | `date` | Last time within the last 90 days this address was seen at either end of a public proxy. | `2026-12-06` |
| `last_usable` | `date` | Last time within the last 90 days a request through a public proxy was answered with this address at either end; empty when none was. | `2026-11-30` |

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
| `exit` | `boolean` | Whether a public proxy's traffic left from this address within the last 90 days: the address a request through the proxy arrives from ("true" or "false"). | `true` |
| `entry` | `boolean` | Whether a public proxy listened on this address within the last 90 days ("true" or "false"). | `true` |
| `protocols` | `string` | Comma-joined protocols of the proxies listening on or leaving from this address; empty when only the address is known. Values are listed below. | `http,https` |
| `num_ports` | `integer` | Number of distinct ports a public proxy listened on at this address; 0 when it is only an exit, or its port is not known. | `1` |
| `num_proxies` | `integer` | Number of distinct public proxies whose traffic left from this address; 0 when it is only an entry. | `2` |
| `country` | `string` | ISO 3166-1 alpha-2 country code of the IP address. | `TH` |
| `last_seen` | `date` | Last time within the last 90 days this address was seen at either end of a public proxy. | `2026-12-06` |
| `last_usable` | `date` | Last time within the last 90 days a request through a public proxy was answered with this address at either end; empty when none was. | `2026-11-30` |

## The full database

The full database needs a license: [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=Public+Proxy+IP+Database+evaluation&products=Public+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=pubproxy-ip-90d) to test the whole file first. With a licensed API key:

```bash
curl -L -o pubproxy_ip_90d_v1.csv.gz "https://api.vpndetection.io/api/v1/database/download?id=pubproxy_ip_90d_v1&format=csvgz&apikey=$APIKEY"
curl -L -o pubproxy_ip_90d_v1.mmdb "https://api.vpndetection.io/api/v1/database/download?id=pubproxy_ip_90d_v1&format=mmdb&apikey=$APIKEY"
```

Today's sample is on [its page](https://vpndetection.io/databases/public-proxy-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=pubproxy-ip-90d), cut from the latest build.

Back to [all VPNDetection sample databases](../).
