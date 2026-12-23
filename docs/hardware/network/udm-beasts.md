---
title: udm-beasts
created: 2022-05-16T02:53:25
modified: 2026-12-23T01:20:57
tags:
  - hardware
  - network
  - infrastructure
  - hl1
  - hl2
  - hl3
aliases:
  - Mordor
id: udm-beasts
---

# UDM-Beasts (`hl1` and `hl2`)

<!-- Access through 10.10.0.1 -->

## Hardware and High Availability

Our firewall is a pair of UniFi UDM Beasts, `hl1` and `hl2`, running in shadow mode. One unit is active and the other is on standby, ready to take over if the active unit fails. They have a shared virtual name `hl3`.

Both are connected to:

- The Ubiquiti aggregation switches, `wario` and `waluigi`, which in turn connect to the Arista 10Gb SFP switches.
- The 24-port Ubiquiti gigabit switches, [`rivendell`](rivendell.md) and [`isengard`](isengard.md).

## Setup

The firewall is set up using the personal setup type, using the elected-admins@redbrick.dcu.ie account (stored in [vaultwarden](../../services/vaultwarden.md)).

2FA is also stored in the same [vaultwarden](../../services/vaultwarden.md) entry as the rest of the login details.

### Automatic Updates

The UDM Beasts are not set up for automatic updates for reliability reasons.

### Network Speeds

We have a 10 GB/s link to DCU's core.

### Users

The current elected admins should all have access to the rbadmin account on the firewall. Rootholders **should not** have access to the firewall unless they are explicitly granted access.

The owner account of the unifi equipment is `rbadmins` (email: elected-admins@redbrick.dcu.ie) with the password stored in [vaultwarden](../../services/vaultwarden.md).

### VPN

see [vpn](vpn.md).

### Updates

The UDM Beasts should be kept up to date at all times using the web interface. Please ensure there are no breaking changes before updating.

> [!ERROR] AUTO UPDATES SHOULD NEVER BE ENABLED! This is to prevent a bad update from breaking the UDM Beasts and thus the entire network. If you are confident that Unifi can produce stable updates, you may turn it on, however please let the next admins know that you have done this (and update these docs with a comment!).

### Advanced Settings

SSH is enabled to allow for rollbacks in case of a bad update _(I warned you!)_.

Remote access is disabled as it should not be needed, the admin `VPN` should provide enough access for you. If it is enabled in future, please update these docs with your reasons.

### Backups

Backups are configured to run every week at 1am on a Sunday. 20 backups are stored at a time, therefore storing 20 weeks of configuration. This should be plenty of time to recover from a bad configuration change.

## VLANs and Firewall Rules

All VLANs are set to isolation mode: devices have internet access and can talk to others on the same VLAN, but not to other VLANs. To allow access across VLANs, add a firewall rule for the specific IPs and ports. This usually also means adding a static route on each affected server.

See the network architecture page for the full VLAN list.

## External Addresses

The UDM Beasts are NATted when they access the Internet. This is because the link address between them and DCU is on a private address.

This NATting is used _only_ for the UDM Beasts themselves, not for the `136.206.16.0/24` network, and is to allow the UDM boxes themselves to access the Internet.

The `136.206.16.0/24` network is routed down to the UDM Beasts, within the DCU network. Essentially there is a route in DCU's network that says "if you want to access `136.206.16.0/24` go to the UDM Beasts".
