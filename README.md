# Home Network Lab & Segmented Infrastructure Design

## Status
Ongoing

---

## Overview
Designed and implemented a physically isolated home network lab to simulate enterprise infrastructure, enabling hands-on experimentation with networking, security, and system integration.

The lab was created to address a real-world constraint where a household member relies on a stable work-from-home network. To avoid disruption, performance impact, or security risk, a dedicated lab environment was established using separate infrastructure.

---

## Environment

- TP-Link ER605 (Router / Gateway)
- TP-Link TL-SG108PE (Managed Switch)
- Asus Dual Band Access Point
- Raspberry Pi (Linux-based endpoint)
- NAS (Network Attached Storage)
- Dedicated LAN (10.0.0.1)

---

## Architecture

- Physically isolated network from primary home network
- Router → Switch → Connected lab devices
- Dedicated IP addressing and gateway configuration
- Foundation for future segmentation and security controls

---

## Core Concepts Applied

- Physical network isolation
- Routing and IP addressing
- Switching and device connectivity
- Traffic flow and communication paths
- Foundational network segmentation

---

## Technical Implementation

- Configured router access and resolved connectivity issues using IP and gateway troubleshooting
- Established dedicated LAN environment and validated device communication
- Integrated multiple devices through managed switch infrastructure
- Prepared Raspberry Pi for Linux-based workloads and future container deployment

---

## Key Insights

- Real-world constraints drive infrastructure design decisions
- Physical isolation enables safe and controlled experimentation
- Networking fundamentals are critical for system reliability and troubleshooting
- Infrastructure should be designed for scalability and future enhancements

---

## Planned Enhancements

- VLAN implementation for advanced segmentation
- Docker deployment on Raspberry Pi
- Security tooling (monitoring, IDS/IPS concepts)
- Secure remote access (SSH hardening, VPN)
- Integration with Azure cloud environment (hybrid architecture)

---

## Documentation

- Network diagrams (to be added)
- Configuration notes
- Troubleshooting logs
