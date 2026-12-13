
# Hardware and System Baseline

## Overview

MARK ONE operates on repurposed legacy consumer hardware,
demonstrating the feasibility of deploying self-hosted
infrastructure within a resource-constrained environment.

## Hardware Specifications

| Component | Specification |
|---|---|
| Platform | HP Laptop |
| Processor | Intel Core i5-4200M |
| Microarchitecture | Haswell |
| Architecture | x86_64 |
| Physical Cores | 2 |
| Logical Threads | 4 |
| Base Frequency | 2.50 GHz |
| Maximum Frequency | 3.10 GHz |
| L3 Cache | 3 MiB |
| Physical Memory | 4 GB |
| Usable Memory | 3.3 GiB |
| Graphics | NVIDIA GeForce 820M |
| Storage | 1 TB |
| Swap | 3.8 GiB |

## Storage Architecture

| Device | Capacity | Mount Point |
|---|---|---|
| /dev/sda | 931.5 GiB | Physical disk |
| /dev/sda1 | 1 GiB | /boot/efi |
| /dev/sda2 | 930.5 GiB | / |

The system utilizes a single physical storage device
with separate EFI and root partitions.

This architecture does not provide storage redundancy.
Independent backups are required to mitigate disk failure.

## Software Environment

| Component | Version |
|---|---|
| Operating System | Ubuntu 26.04.1 LTS |
| Docker Engine | 29.10.2 |
| Management Interface | CasaOS |
| Network Configuration | Netplan |
| Remote Administration | OpenSSH |

## Initial Performance Baseline

Recorded: December 13, 2026

| Metric | Observed Value |
|---|---|
| Used Memory | 896 MiB |
| Available Memory | 2.4 GiB |
| Buffer/Cache | 2.0 GiB |
| Swap Usage | 0 B |
| 1-Minute Load Average | 0.09 |
| 5-Minute Load Average | 0.04 |
| 15-Minute Load Average | 0.05 |
| System Uptime | 1 hour 4 minutes |

These measurements represent a point-in-time observation
following initial infrastructure deployment, rather than
a controlled performance benchmark.

## Hardware Limitations

- Limited physical memory.
- Legacy processor architecture.
- Single-disk storage without redundancy.
- Intermittent wireless connectivity observed during deployment.
- Hardware virtualization availability requires verification.

## Design Decisions

- Prioritize lightweight containerized services.
- Avoid unnecessary graphical desktop environments.
- Monitor resource utilization before deploying new services.
- Maintain independent copies of critical data.
- Prefer wired connectivity for long-term operation.

## Diagnostic Commands

System specifications were collected using:

```bash
lscpu
free -h
lsblk
cat /etc/os-release
docker --version
uptime
```
