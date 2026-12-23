---
title: index
created: 2026-09-03T01:44:40
modified: 2026-12-23T10:50:18
tags:
  - sewer
  - details
  - getting-started
  - hardware
aliases:
  - Sewer
id: sewer
---

# Sewer Cluster

## What is the Sewer Cluster?

The sewer cluster is a trio of systems named after the teenage mutant ninja turtles. They make up redbrick dev cluster.

## What Does it Do?

The sewer cluster is hooked up with nomad and consul just like aperture, so it's the perfect place to test new services. The sewer cluster boxes also have GPUs in them, which lets them run AI workloads. Anything hosted by redbrick that uses an AI model is hosted here.

The sewer cluster lives on the Dev Internal VLAN at `10.10.11.0/24`

## Hardware

- [Donatello](./donatello.md)
- [Raphael](./raphael.md)
- [Michelangelo](./michelangelo.md)
