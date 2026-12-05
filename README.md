<div align="center">

# Portfolio Lab — Google Cloud

**20 solution-oriented infrastructure labs**

![Portfolio Lab project cover](assets/readme/cover.png)

[Lab catalog](GCP/README.md) · [Progress and evidence](GCP/PROGRESS.md) · [Thai documentation](README.th.md)

![Google Cloud](https://img.shields.io/badge/Google_Cloud-20_solution_labs-4285f4?logo=googlecloud) ![Status](https://img.shields.io/badge/Status-Guide--ready-2563eb)

</div>

## Overview

A collection of infrastructure solution guides for designing, building, operating and troubleshooting Google Cloud systems. Each lab includes application and infrastructure materials, architecture references, operational exercises and evidence templates.

**Current checkpoint:** All 20 guides are Guide-ready, based on the October 25 publication. The documented acceptance checkpoint reports 81/81 repository checks. Cloud verification remains Not run for all 20 labs; repository checks are not proof of successful cloud deployment.

## Features and lab catalog

| Labs | Learning focus |
| --- | --- |
| 01–05 | Multi-zone web, private inventory, CDN/HTTPS, serverless booking, three-tier orders |
| 06–10 | Private file processing, queued orders, batch reporting, webhooks, caching |
| 11–15 | GKE, cross-service tracing, parallel processing, secure delivery, private connectivity |
| 16–20 | Migration, recovery, environment factory, observability, reservation handoff |

Each lab covers build, deploy, verification, operation, troubleshooting, change requests and cleanup.

## Visual previews

These existing design images describe proposed solutions, not live deployments.

| Multi-zone web | Private inventory |
| :---: | :---: |
| ![Lab 01 design](GCP/LAB-001-multi-zone-web/assets/diagrams/solution-preview.png) | ![Lab 02 design](GCP/LAB-002-private-inventory/assets/diagrams/solution-preview.png) |

## Tech stack

Google Cloud, Terraform and lab-specific application code, networking, IAM, compute, containers, storage and observability services.

## Getting started

Start with the [GCP lab index](GCP/README.md), select a solution, then follow its prerequisites and guide in an isolated project. Review costs before provisioning and complete the cleanup steps. Lab 14 release operations require explicit opt-in.

## Documentation and verification

- [Roadmap](GCP/ROADMAP.md) and [ACE coverage matrix](GCP/ACE-COVERAGE.md)
- [Progress and cloud verification](GCP/PROGRESS.md)
- [Definition of done](PLAN.md)
- [Diagram standard](docs/diagram-style.md), [quality acceptance](docs/quality-acceptance.md) and [diagram audit](docs/diagram-audit.md)
- [Repository acceptance checkpoint](https://github.com/somkid-s5/Portfolio-Lab/actions/runs/40172755055)

The [original prototype](test/lab-test-2/README.md) is retained as a design example. Do not represent guide completion as deployment evidence.

