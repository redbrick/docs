---
title: nexus
created: 2026-12-22T23:47:25
modified: 2026-12-23T00:12:13
tags:
  - hardware
  - details
  - kvm
  - infrastructure
aliases:
  - Nexus
id: nexus
---

# Nexus

Nexus is our KVM switch. It let's admins quickly and easily get physical shell access on any of our servers. It's an ancient Dell Poweredge KVM switch. It's internal IP address is .

Every server is connected to `nexus` using a KVM adapter (a funny looking dongle with an rj45 connector on one end and a VGA and USB connector on the other). Red cables are used to connect the KVM adapters to `nexus`.

## Where to Find

- **Internal**:
    - `10.10.0.100` - Default VLAN
