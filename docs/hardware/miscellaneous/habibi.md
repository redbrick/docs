---
title: habibi
created: 2026-06-16T19:17:25
modified: 2026-12-23T00:32:11
tags:
  - hardware
  - details
  - habibi
  - dns
  - infrastructure
aliases:
  - Habibi
id: habibi
---

# Habibi

## Details

- **Type**: Dell R6515
- **OS**: Debian 13
- **CPU**: Intel(R) Xeon(R) CPU E5-2687W v3 @ 3.10GHz
- **RAM**: 256GB
- **Storage**: 2x 300GB SATA HDDs (hardware RAID)

`habibi` is one of the machines donated to us by susquehana. It currently runs Bind9 and serves as the authoritative DNS server for all our domains (and some other societies' domains)

## Where to Find

- **Internal**:
    - `10.10.10.31` - Prod Internal
- **External**:
    - `136.206.15.53` - Prod External (via port forwarding)
    - `ns1.redbrick.dcu.ie`

## Services

- [DNS](../../services/bind.md) (Bind9)
