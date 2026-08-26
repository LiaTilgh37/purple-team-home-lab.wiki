# 🏹 Threat Hunting & Purple Team Detection Engineering Lab Wiki

Welcome to the technical documentation for the _Threat Hunting & Purple Team Detection Engineering Lab_! This Wiki explains how the lab is designed, built, validated, and improved over time.

This project uses a segmented Proxmox environment to reproduce controlled adversary behavior, collect security telemetry in Elastic, conduct hypothesis-driven threat hunts, and translate investigation findings into version-controlled detection content. It also applies infrastructure automation, configuration management, software-engineering practices, and security-as-code workflows to make the environment reproducible.

> **Project status:** _Active development_. Wiki pages and project components are labeled as _Implemented_, _In Progress_, or _Planned_ so that proposed work is not presented as completed work.

## Wiki Navigation - Start Here

Below are some of the links you should check out first before attempting to reproduce this project. They will give you good introductory information on what this lab is about, which materials you need, and how to get started. Step-by-step instructions on how to recreate this lab can be found on the pages that pertain to the [Project Roadmap](#project-roadmap) section. Have fun!

- [Project Scope & Objectives](#scope--objectives)
- [Lab Architecture](#lab-architecture)
- [Project Roadmap](#project-roadmap)
- [Responsible Use](#responsible-use)

## Wiki Navigation - Other Topics

For a more detailed documentation guide, feel free to explore the next link categories in any order.

### Infrastructure and Configuration

- Proxmox Foundation
- Terraform Infrastructure
- Ansible Configuration Management
- Windows & Active Directory
- Linux Systems
- Kubernetes Environments

### Detection and Validation

- Elastic Security
- Telemetry Strategy
- Purple-Team Validation Workflow
- Adversary Emulation
- Threat-Hunting Methodology
- Detection-Engineering Standard
- Detection Coverage

### Automation, Measurement, and Research

- Security Automation
- Continuous Validation
- Cybersecurity Metrics and Data Science
- Generative AI Research
- Future Improvements

### Project Records and Support

- Architecture Decision Records
- Risk Register
- Troubleshooting
- Case Studies
- Lessons Learned and Retrospectives
- Glossary

## Purpose of This Wiki

The repository's `README.md` file provides a concise public introduction to the project. This Wiki contains the detailed documentation, including:

- Project scope, requirements, and decisions
- Physical and logical architecture
- Network segmentation and trust boundaries
- Proxmox, Terraform, and Ansible implementation
- Windows, Active Directory, Linux, Elastic, and Kubernetes configuration
- Telemetry requirements and validation procedures
- Adversary-emulation scenarios and safety controls
- Threat-hunting and detection-engineering methodology
- Automation, metrics, troubleshooting, and lessons learned
- Completed attack-to-detection case studies

## Project at a Glance

### Scope & Objectives

In this lab project...

### Workflow

The central purple-team workflow is a repeatable feedback loop, as represented in the graph below:

```mermaid
flowchart TD
    A["Select ATT&CK behavior"] --> B["Form hunt hypothesis"]
    B --> C["Identify required telemetry"]
    C --> D["Execute controlled simulation"]
    D --> E["Investigate activity"]
    E --> F["Identify coverage gaps"]
    F --> G["Create or tune detection"]
    G --> H["Retest and document"]
    H -. "Next scenario" .-> A
```

Each exercise compares expected behavior with observed telemetry. The result may be a validated detection, a tuned rule, an improved data source, a documented visibility gap, or a new hunt hypothesis.

## Lab Architecture

These are descriptions/information of what has been used in this project.

### Physical Host

| Component      | Specification            |
| -------------- | ------------------------ |
| **Platform**   | Beelink EQR6 mini PC     |
| **Processor**  | AMD Ryzen 7 6800H        |
| **Memory**     | 32 GB RAM                |
| **Storage**    | 1 TB SSD                 |
| **Networking** | Dual Ethernet interfaces |
| **Hypervisor** | Proxmox VE               |

### Planned Trust Zones

| Zone           | Proxmox Bridge    | Purpose                                                        |
| -------------- | ----------------- | -------------------------------------------------------------- |
| **Management** | Management bridge | Proxmox administration and controlled management access        |
| **Kubernetes** | `vmbr10`          | Control plane, worker nodes, and container-security testing    |
| **Enterprise** | `vmbr20`          | Active Directory, Windows clients, and enterprise attack paths |
| **Attacker**   | `vmbr30`          | Kali Linux and authorized adversary emulation                  |

> **Note:** Exact addresses, credentials, tokens, public endpoints, and other sensitive environment-specific values are intentionally excluded from public documentation.

```mermaid
flowchart TD
    Admin["Administration System"] --> PVE["Proxmox Host"]
    PVE --> MGMT["Management Zone"]
    PVE --> ENT["Enterprise Zone - vmbr20"]
    PVE --> ATK["Attacker Zone - vmbr30"]
    PVE --> K8S["Kubernetes Zone - vmbr10"]
    ENT --> ELK["Elastic"]
    ATK -. "Controlled simulations" .-> ENT
    K8S --> ELK
```

### Planned Virtual Systems

| System                       | Role                                       | vCPU | RAM  | Disk  |
| ---------------------------- | ------------------------------------------ | ---- | ---- | ----- |
| **Kali Linux**               | Adversary emulation                        | 2    | 2 GB | 60 GB |
| **Windows Server 2022**      | Active Directory domain controller and DNS | 4    | 4 GB | 80 GB |
| **Windows 11 Client One**    | Instrumented domain endpoint               | 2    | 3 GB | 60 GB |
| **Windows 11 Client Two**    | Instrumented domain endpoint               | 2    | 3 GB | 60 GB |
| **Ubuntu/Elastic**           | ELK Stack                                  | TBD  | TBD  | TBD   |
| **Ansible Controller**       | Configuration-management control node      | TBD  | TBD  | TBD   |
| **Kubernetes Control Plane** | Cluster orchestration                      | 3    | 6 GB | 80 GB |
| **Kubernetes Worker One**    | Container workloads                        | 2    | 3 GB | 40 GB |
| **Kubernetes Worker Two**    | Container workloads                        | 2    | 3 GB | 40 GB |

Resource assignments may be adjusted after performance and telemetry-ingestion testing. 

> **Note:** The entire environment does not need to run at full capacity simultaneously though!

## Project Roadmap

This lab is organized into **eleven** phases. The early phases establish safe and reproducible infrastructure; the later phases use that foundation to validate adversary behaviors, hunts, and detections. More specifically, the first six phases establish the lab and its required telemetry. Phases 7 and 8 form the core purple-team validation loop: simulate a behavior, investigate the evidence, identify gaps, create or tune a detection, and retest. Phases 9, 10, and 11 build on that validated workflow.

| Phase | Detailed Wiki Page                     |
| ----- | -------------------------------------- |
| 1     | Foundation & Governance                |
| 2     | Proxmox & Network Segmentation         |
| 3     | Infrastructure Provisioning            |
| 4     | Configuration Management               |
| 5     | Active Directory Environment           |
| 6     | Elastic & Telemetry                    |
| 7     | Adversary Emulation                    |
| 8     | Threat Hunting & Detection Engineering |
| 9     | Automation & CI                        |
| 10    | Container & Kubernetes Security        |
| 11    | Case Studies & Retrospectives          |

> **Note:** Wiki pages for each phase of this project may not have been created or populated yet!

## Documentation Standards

To keep the project accurate and reproducible, I have adopted some musts, such as:

- _Implemented_ means the component was built and verified in the lab.
- _In Progress_ means configuration or testing is actively underway.
- _Planned_ means the component is part of the approved design but has not yet been implemented.
- Procedures record prerequisites, ordered steps, validation checks, cleanup, and known limitations.
- Expected results are separated from observed evidence.
- Manual changes are documented when they cannot be automated.
- Public screenshots, logs, queries, and configuration examples are sanitized.
- Failures and troubleshooting decisions are documented alongside successful results.

## Getting Help

If you encounter a problem while reviewing or reproducing the lab, follow the steps below:

1. Check the Wiki page for the affected phase.
2. Review Troubleshooting and the repository's `docs/troubleshooting/` folder.
3. Search existing GitHub Issues.
4. Open a new Issue describing the expected result, actual result, relevant phase, sanitized logs, and troubleshooting already attempted.

> **Note:** Never include credentials, tokens, private keys, personal information, private addressing, or other sensitive data in an issue!

## Maintainer

This project and its Wiki are created and maintained by **Lia** as an ongoing cybersecurity engineering and research lab.

Suggestions and corrections are welcome through GitHub Issues! Future contributors will be credited through the repository's Git history and GitHub contributor list.

## Responsible Use

This project is intended solely for authorized testing, defensive research, and education. Adversary simulations must remain restricted to isolated systems owned or explicitly authorized by the person performing the test. Do not use the procedures or code against external or production systems without explicit authorization.