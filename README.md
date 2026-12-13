
# MARK ONE

### Self-Hosted Infrastructure & Security Lab

![Ubuntu](https://img.shields.io/badge/Ubuntu-Server-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Administration-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Status](https://img.shields.io/badge/Status-Active_Development-2EA043?style=for-the-badge)

## Overview

MARK ONE is a self-hosted computing infrastructure project developed by repurposing legacy consumer hardware into a dedicated Linux server.

The project explores practical system administration, network configuration, containerized services, private cloud storage, infrastructure security, and automation within a resource-constrained environment.

## Objectives

- Establish an independently managed computing environment.
- Develop practical Linux administration skills.
- Deploy and manage containerized services.
- Establish secure remote access.
- Implement infrastructure monitoring and automation.
- Develop an environment for cybersecurity experimentation.

## Hardware Specifications

| Component | Specification |
|---|---|
| Platform | HP Laptop |
| Processor | Intel Core i5 |
| Memory | 4 GB RAM |
| GPU | NVIDIA GeForce 820M |
| Network | Wireless / Ethernet |
| Operating System | Ubuntu Server |

## Technology Stack

| Technology | Purpose |
|---|---|
| Ubuntu Server | Base operating system |
| Docker | Containerized application deployment |
| CasaOS | Infrastructure and application management |
| OpenSSH | Remote system administration |
| Netplan | Network configuration |
| systemd | Service management |
| Bash | System configuration |

## System Architecture

```mermaid
flowchart TD
    A[Administrator Workstation] -->|SSH| B[Local Network]
    A -->|HTTP| B
    B --> C[MARK ONE]
    subgraph Server Infrastructure
        C --> D[Ubuntu Server]
        D --> E[OpenSSH]
        D --> F[Docker Engine]
        D --> G[CasaOS]
        G --> F
        G --> H[Personal File Storage]
        F --> I[Containerized Services]
    end
```

## Implementation Progress

### Phase I — Infrastructure Deployment

- [x] Legacy hardware repurposing
- [x] Ubuntu Server installation
- [x] Wireless network configuration
- [x] SSH remote administration
- [x] Docker deployment
- [x] CasaOS installation
- [x] Personal file storage configuration

### Phase II — Security and Remote Access

- [ ] Tailscale integration
- [ ] SSH key-based authentication
- [ ] Firewall configuration
- [ ] System hardening
- [ ] Remote access verification

### Phase III — Automation and Observability

- [ ] System resource monitoring
- [ ] Automated backup management
- [ ] Disk health monitoring
- [ ] Python-based administration scripts
- [ ] Centralized logging

### Phase IV — Cybersecurity Lab

- [ ] Network traffic analysis
- [ ] Security event monitoring
- [ ] Intrusion detection
- [ ] Incident investigation
- [ ] Detection engineering experiments

## Engineering Challenges

### Wireless Network Configuration

Configured wireless connectivity on a headless Ubuntu Server using Netplan and YAML-based network configuration.

### Network Instability

Investigated intermittent wireless disconnections through kernel messages, network diagnostics, and service-level troubleshooting.

### Interrupted Service Deployment

Encountered an interrupted CasaOS installation. Investigated connectivity and running processes before successfully completing deployment.

### Resource Constraints

The infrastructure operates with 4 GB of physical memory, requiring careful consideration of service selection and resource utilization.

## Security Considerations

Security hardening is an ongoing component of the project.

The intended architecture prioritizes private network access, encrypted administration, restricted service exposure, and controlled authentication.

## Project Philosophy

Infrastructure is not merely about deploying services. It is about understanding the underlying systems, their dependencies, operational limitations, and security implications.

---
## Technical Documentation

- [Hardware Specifications and Performance Baseline](docs/hardware.md)


**Maintained by Aum Mange**

Project initiated: December 2026
