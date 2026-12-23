---
title: index
created: 2026-12-23T01:06:00
modified: 2026-12-23T01:08:01
tags:
  - hardware
  - network
  - details
  - infrastructure
aliases:
  - Redbrick Network Architecture
id: index
---

# Redbrick Network Architecture

## Overview

The network is built around two UniFi UDM Beasts, `hl1` and `hl2`, running in shadow mode. They connect to two layers of switching:

- **10Gb SFP:** The UDMs connect to two Ubiquiti aggregation switches, `wario` and `waluigi`, which in turn connect to two Arista 10Gb SFP switches.
- **1GbE:** The UDMs also connect to two Ubiquiti 24-port gigabit switches, `rivendell` and `isengard`.

Devices with SFP NICs connect to the Arista switches. Everything else connects to `rivendell` or `isengard`.

## VLANs

VLANs separate different types of traffic and let us apply different rules to different types of devices.

| VLAN | Name          | Subnet            | Purpose                                                         |
| ---: | ------------- | ----------------- | --------------------------------------------------------------- |
|    1 | Default       | `10.10.0.0/24`    | Default network                                                 |
|   10 | Prod Internal | `10.10.10.0/24`   | Production servers that need to be accessible internally        |
|   11 | Dev Internal  | `10.10.11.0/24`   | Internal development servers                                    |
|   12 | Mirrors       | `10.10.12.0/24`   | Mirror servers                                                  |
|   16 | Prod External | `136.206.16.0/24` | Production servers that need to be accessible from the internet |
|   20 | Login         | `10.10.20.0/24`   | Login boxes                                                     |
|   30 | Storage       | `10.10.30.0/24`   | Storage servers                                                 |
|   40 | Management    | `10.10.40.0/24`   | Server management by the sysadmins                              |
|   99 | Void          | `10.10.99.0/24`   | Unconfigured devices                                            |

## Inter-VLAN Access

All VLANs run in isolation mode. Devices have internet access and can communicate with other devices on the same VLAN, but not with devices on other VLANs.

When something needs access to a resource on another VLAN:

1. Add a firewall rule allowing traffic between the specific IPs and ports.
2. If needed, add a static route on each affected server. This is usually required.

# Device IP Addresses

See the network architecture page for details of each VLAN.

| Device       | Internal IPs                | External IP                         | DNS names                                           |
| ------------ | --------------------------- | ----------------------------------- | --------------------------------------------------- |
| Glados       | `10.10.10.4`                | `136.206.16.4`                      | `glados.redbrick.dcu.ie`                            |
| Wheatley     | `10.10.10.5`                | `136.206.16.5`                      | `wheatley.redbrick.dcu.ie`                          |
| Chell        | `10.10.10.6`                | `136.206.16.6`                      | `chell.redbrick.dcu.ie`                             |
| Mirage       | `10.10.0.9`, `10.10.30.9`   |                                     |                                                     |
| Anubis       | `10.10.0.10`, `10.10.30.10` |                                     |                                                     |
| Europa       | `10.10.20.24`               | `136.206.16.24`                     | `europa.redbrick.dcu.ie`                            |
| Callisto     | `10.10.20.25`               | `136.206.16.25`                     | `callisto.redbrick.dcu.ie`, `login.redbrick.dcu.ie` |
| habibi       | `10.10.10.31`               | `136.206.16.53` (port 53 forwarded) |                                                     |
| donatello    | `10.10.11.44`               |                                     |                                                     |
| raphael      | `10.10.11.45`               |                                     |                                                     |
| michelangelo | `10.10.11.46`               |                                     |                                                     |
| phanes       | `10.10.12.60`               | `136.206.16.60`                     | `phanes.redbrick.dcu.ie`, `deb.redbrick.dcu.ie`     |
