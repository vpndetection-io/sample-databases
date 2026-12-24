# Hosting IP

IP ranges belonging to hosting and cloud providers.

| Field | Value |
| --- | --- |
| ID | `hosting_ip_v1` |
| Formats | `csvgz`, `mmdb` |
| Update frequency | Daily |
| Full database | 500,965 entries, 3.43 MB as CSV and 6.04 MB as MMDB, on 2026-12-22 |
| This sample | 100 rows from the 2026-12-22 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=Hosting+IP+Database+evaluation&products=Hosting+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=hosting-ip) |
| Docs | [docs.vpndetection.io/database/hosting-ip/hosting-ip](https://docs.vpndetection.io/database/hosting-ip/hosting-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=hosting-ip) |

## Files

- [`hosting_ip_v1.sample.csv`](hosting_ip_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`hosting_ip_v1.sample.csv.gz`](hosting_ip_v1.sample.csv.gz): the same rows gzipped, as the full database ships
- [`hosting_ip_v1.sample.mmdb`](hosting_ip_v1.sample.mmdb): the same rows as an MMDB, to look up by IP address

## Overview

Programs live at these addresses. A contact form filled in from one was probably filled in by a script, and that makes the file worth having at the door.

It should be the last file you ask, because three kinds of visitor you may want are in it too:

- **People on a relay**, who browse through a hosting company without knowing it. [Relay IP](https://docs.vpndetection.io/database/relay-ip/relay-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=hosting-ip) has them.
- **Programs you asked for**: search crawlers, your payment provider's webhooks, the uptime service you pay for. [Bot IP](https://docs.vpndetection.io/database/bot-ip/bot-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=hosting-ip) has them, by name.
- **People on a VPN**, since VPN services rent their servers here. If you'd rather ask them for a code than refuse them, check [VPN IP](https://docs.vpndetection.io/database/vpn-ip/vpn-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=hosting-ip) before this file.

What is left is mostly what you came to stop. A range is listed for what it is, though, and not for anything done from it, so in most places [ask before you refuse](https://docs.vpndetection.io/guides?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=hosting-ip).

An empty `provider` is common, and means only that we don't know whose servers these are. `confidence` says how sure we are that they are servers, named or not.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `start_ip` | `ipaddress` | Start IP of the IP range. | `1.0.0.0` |
| `end_ip` | `ipaddress` | End IP of the IP range. | `1.0.0.255` |
| `provider` | `string` | Hosting provider's unique ID. | `aws` |
| `confidence` | `string` | Confidence of the correctness of this observation. | `medium` |
| `last_seen` | `date` | Last time this observation was made. | `2026-12-21` |

### MMDB (`mmdb`)

Each record is looked up by IP address and holds:

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `provider` | `string` | Hosting provider's unique ID. | `aws` |
| `confidence` | `string` | Confidence of the correctness of this observation. | `medium` |
| `last_seen` | `date` | Last time this observation was made. | `2026-12-21` |

## The full database

The full database needs a license: [request an evaluation](https://vpndetection.io/contact?purpose=evaluation&subject=Hosting+IP+Database+evaluation&products=Hosting+IP+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=hosting-ip) to test the whole file first. With a licensed API key:

```bash
curl -L -o hosting_ip_v1.csv.gz "https://api.vpndetection.io/api/v1/database/download?id=hosting_ip_v1&format=csvgz&apikey=$APIKEY"
curl -L -o hosting_ip_v1.mmdb "https://api.vpndetection.io/api/v1/database/download?id=hosting_ip_v1&format=mmdb&apikey=$APIKEY"
```

Today's sample is on [its page](https://vpndetection.io/databases/hosting-ip?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=hosting-ip), cut from the latest build.

Back to [all VPNDetection sample databases](../).
