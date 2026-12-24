# Public Proxy IP 14d

Addresses where public proxies listened or their traffic exited in the last 14 days, each flagged entry, exit or both.

| Field | Value |
| --- | --- |
| ID | `pubproxy_ip_14d_v1` |
| Formats | `csvgz`, `mmdb` |
| Update frequency | Daily |
| Full database | 28,681 entries, 238 KB as CSV and 2.12 MB as MMDB, on 2026-12-22 |
| This sample | 100 rows from the 2026-12-22 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=Public+Proxy+IP+Database+evaluation&products=Public+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=pubproxy-ip-14d) |
| Docs | [docs.vpndetection.io/database/pubproxy-ip/pubproxy-ip-14d](https://docs.vpndetection.io/database/pubproxy-ip/pubproxy-ip-14d?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=pubproxy-ip-14d) |

## Files

- [`pubproxy_ip_14d_v1.sample.csv`](pubproxy_ip_14d_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`pubproxy_ip_14d_v1.sample.csv.gz`](pubproxy_ip_14d_v1.sample.csv.gz): the same rows gzipped, as the full database ships
- [`pubproxy_ip_14d_v1.sample.mmdb`](pubproxy_ip_14d_v1.sample.mmdb): the same rows as an MMDB, to look up by IP address

## Overview

Your access log already knows whether you have this problem. Take the addresses that public proxies send from, and count what each of them did on your site:

```bash
gunzip -c pubproxy_ip_14d_v1.csv.gz | awk -F, '$2 == "true" { print $1 }' > exits.txt

awk 'NR == FNR { seen[$1]; next }
     $1 in seen { n[$1 " " substr($6, 2)]++ }
     END { for (k in n) print n[k], k }' exits.txt access.log | sort -rn
```

Each line it prints is a count, an address and a method, for a log in the combined format that nginx and Apache write. A few `GET`s are somebody reading, and you can leave them alone. A pile of `POST`s is somebody trying passwords or filling in forms, so put the [1 day file](https://docs.vpndetection.io/database/pubproxy-ip/pubproxy-ip-1d?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=pubproxy-ip-14d) at that door.

If nothing matches, check the first column of the log before you celebrate. Behind a load balancer it may hold [your own proxy's address](https://docs.vpndetection.io/get-started/visitor-address?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=pubproxy-ip-14d) on every line.

`num_proxies` says how many proxies send from an address. Above 20 it is usually a Tor node, so [your rule for Tor](https://docs.vpndetection.io/guides?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=pubproxy-ip-14d) fits it better than the one for a proxy.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `ip` | `ipaddress` | IP address a public proxy listened on, or sent its traffic out from, within the last 14 days. | `1.0.170.50` |
| `exit` | `boolean` | Whether a public proxy's traffic left from this address within the last 14 days: the address a request through the proxy arrives from. | `false` |
| `entry` | `boolean` | Whether a public proxy listened on this address within the last 14 days. | `true` |
| `protocols` | `string` | Comma-joined protocols of the proxies listening on or leaving from this address; empty when only the address is known. Values are listed below. | `socks4` |
| `num_ports` | `integer` | Number of distinct ports a public proxy listened on at this address; 0 when it is only an exit, or its port is not known. | `1` |
| `num_proxies` | `integer` | Number of distinct public proxies whose traffic left from this address; 0 when it is only an entry. | `0` |
| `country` | `string` | ISO 3166-1 alpha-2 country code of the IP address. | `TH` |
| `last_seen` | `date` | Last time within the last 14 days this address was seen at either end of a public proxy. | `2026-12-21` |
| `last_usable` | `date` | Last time within the last 14 days a request through a public proxy was answered with this address at either end; empty when none was. | `2026-12-21` |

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
| `exit` | `boolean` | Whether a public proxy's traffic left from this address within the last 14 days: the address a request through the proxy arrives from ("true" or "false"). | `false` |
| `entry` | `boolean` | Whether a public proxy listened on this address within the last 14 days ("true" or "false"). | `true` |
| `protocols` | `string` | Comma-joined protocols of the proxies listening on or leaving from this address; empty when only the address is known. Values are listed below. | `socks4` |
| `num_ports` | `integer` | Number of distinct ports a public proxy listened on at this address; 0 when it is only an exit, or its port is not known. | `1` |
| `num_proxies` | `integer` | Number of distinct public proxies whose traffic left from this address; 0 when it is only an entry. | `0` |
| `country` | `string` | ISO 3166-1 alpha-2 country code of the IP address. | `TH` |
| `last_seen` | `date` | Last time within the last 14 days this address was seen at either end of a public proxy. | `2026-12-21` |
| `last_usable` | `date` | Last time within the last 14 days a request through a public proxy was answered with this address at either end; empty when none was. | `2026-12-21` |

## The full database

The full database needs a license: [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=Public+Proxy+IP+Database+evaluation&products=Public+Proxy+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=pubproxy-ip-14d) to test the whole file first. With a licensed API key:

```bash
curl -L -o pubproxy_ip_14d_v1.csv.gz "https://api.vpndetection.io/api/v1/database/download?id=pubproxy_ip_14d_v1&format=csvgz&apikey=$APIKEY"
curl -L -o pubproxy_ip_14d_v1.mmdb "https://api.vpndetection.io/api/v1/database/download?id=pubproxy_ip_14d_v1&format=mmdb&apikey=$APIKEY"
```

It's part of [Public Proxy IP](https://vpndetection.io/databases/public-proxy-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=pubproxy-ip-14d) on vpndetection.io.

Back to [all VPNDetection sample databases](../).
