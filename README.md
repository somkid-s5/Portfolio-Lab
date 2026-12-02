<div align="center">

# Portfolio Lab — Google Cloud

**20 solution-oriented infrastructure lab guides**

![Portfolio Lab project cover](https://raw.githubusercontent.com/somkid-s5/portfolio-site/07f798eae932ed1cb2163a86c2191651b59287e2/public/work/portfolio-lab.png)

![Google Cloud](https://img.shields.io/badge/Google_Cloud-20_solution_labs-4285f4?logo=googlecloud)
![Status](https://img.shields.io/badge/Status-Guide--ready-2563eb)

</div>

## Overview

ห้องทดลองสำหรับออกแบบ สร้าง Deploy ทดสอบ แก้ปัญหา และดูแลระบบบน Cloud พร้อมบันทึกผลเป็น **Portfolio Case Study** ที่ตรวจย้อนกลับได้

## Features

- 20 solution guides with application and infrastructure materials.
- Build, deploy, test, operate, troubleshoot, change and cleanup exercises.
- Expected/Actual/Evidence templates and explicit cloud verification status.

## Visual previews

The following are existing architecture design previews from the individual labs; they illustrate proposed solutions rather than deployed cloud environments.

| Multi-zone web application | Private inventory |
| :---: | :---: |
| ![Lab 01 design](GCP/LAB-001-multi-zone-web/assets/diagrams/solution-preview.png) | ![Lab 02 design](GCP/LAB-002-private-inventory/assets/diagrams/solution-preview.png) |

## Getting started — Google Cloud 20 Solution Labs

เริ่มที่ **[GCP Lab Index: คู่มือครบทั้ง 20 เรื่อง](GCP/README.md)** เพื่อเลือก Lab และเข้าถึง README แต่ละเรื่องโดยตรง ไม่ต้องเริ่มจากเอกสารวางแผน

- [Roadmap — ภาพรวม Architecture และทักษะ](GCP/ROADMAP.md)
- [ACE Exam Coverage Matrix — ตาม Exam Guide ปัจจุบัน](GCP/ACE-COVERAGE.md)
- [Progress — Guide-ready แยกจาก Cloud Verification](GCP/PROGRESS.md)
- [PLAN — Definition of Done และข้อจำกัด](PLAN.md)
- [Diagram Design — Visual Standard](docs/diagram-style.md)
- [Quality Acceptance — ขอบเขตการตรวจรับ](docs/quality-acceptance.md)
- [Diagram Alignment Audit — รูปแบบภาพเหมือนกันจริงหรือยัง](docs/diagram-audit.md)

**สถานะ:** คู่มือและโค้ดประกอบสำหรับ Lab 01–20 เผยแพร่บน `main` ระดับ **Guide-ready** (ประวัติการตรวจรับ: [PR #1](https://github.com/somkid-s5/Portfolio-Lab/pull/1)); **ยังไม่มีหลักฐานว่า Deploy และ Cloud Verify จริง** และไม่ได้สร้างเว็บไซต์ Portfolio. เริ่มลงมือจาก [GCP/README.md](GCP/README.md) ได้ทันทีโดยใช้ Project Sandbox และตรวจค่าใช้จ่ายก่อนสร้างทรัพยากร

> ทุก Lab ต้องมีโจทย์ที่ตรวจได้, Diagram อธิบายระบบ, Build/Deploy/Test/Operate/Troubleshoot/Change Request/Cleanup, และช่องบันทึก Expected/Actual/Evidence โดยไม่อ้างว่า CI ผ่านเท่ากับรันบน GCP ผ่าน

[Lab Test 2 — ต้นแบบคู่มือและ Diagram](test/lab-test-2/README.md) ยังเก็บไว้เป็นตัวอย่างการออกแบบ ไม่ใช่ Cloud-verified case study
