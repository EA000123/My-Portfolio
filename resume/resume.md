# Elayarasan Ramalingam

**Senior IIoT Solutions Architect · Industrial Automation · Multi-Tenant Platform Delivery · 11+ Years**

📍 Hyderabad, India · 📞 +91 6379916120 · ✉ [elayarasanram90@gmail.com](mailto:elayarasanram90@gmail.com) · 💻 [github.com/EA000123](https://github.com/EA000123) · 🔗 [linkedin.com/in/elayarasan-ramalingam](https://www.linkedin.com/in/elayarasan-ramalingam)

**[📥 Download Resume (PDF)](resume/resume.pdf)** · **[Project case studies](#signature-projects)** · **[AWS Learning (Phases 0–10 complete)](learning/aws-roadmap.html)** · **[Work log](worklog/2026-10-07-hypergrid-v7-snapshot.html)**

---

## Profile Summary

Senior IIoT Solutions Architect with 11+ years spanning deep PLC / HMI programming and end-to-end Industrial IoT platform delivery. **Scaled the HyperGrid multi-tenant IIoT platform from 0 to 8 tenants and 19 production gateways in 6 months** across five industries — wire & cable, automotive, auto components, steel/precision metals, and textiles — with 89% fleet uptime and real-time data on every gateway.

Architect of the Client → Deployment → Gateway namespace, the 3-topic MQTT pattern (data / event / command) with bidirectional control, calculation-type taxonomies (BOOLEAN / INSTANTANEOUS / CUMULATIVE) that model both discrete and continuous manufacturing on a single platform, and the SETPOINT ↔ ACTUAL process-control pairing used in textile finishing.

**Hands-on AWS builder:** designed and ran a live PLC-to-cloud pipeline (MQTT/TLS → IoT Core → DynamoDB → Lambda) with CloudWatch alarms, SNS alerting, CloudTrail auditing and security hardening (MFA, least-privilege IAM, KMS, Access Analyzer), documented on [GitHub](https://github.com/EA000123/aws-iot-live-pipeline).

Deep multi-vendor PLC fluency across Mitsubishi, Beckhoff, Siemens, ABB (CoDeSys), Schneider, Delta, Lingchen, Inovance, Allen-Bradley, plus Fanuc CNC via FOCAS. Full lifecycle from requirements and FAT to on-site commissioning, operator training, and post-deployment support. Pursuing AWS Solutions Architect – Associate (SAA-C03) and ISA/IEC 62443 for Senior IIoT Solutions Architect roles across India, Germany and the Gulf.

---

## Core Skills

**IIoT Platforms & Architecture:** HyperGrid multi-tenant platform, FAQTIS onboarding console, Client → Deployment → Gateway namespace, 3-topic MQTT hierarchy with bidirectional commands, land-and-expand pattern, device-presence monitoring, categorised downtime capture, ISA-95-style machine/process separation.

**Cloud & Edge (AWS):** IoT Core (Things, X.509 PKI, per-Thing policies, Rules Engine), Lambda, DynamoDB, SNS / SQS, S3 + Athena data lake, CloudWatch (alarms, dashboards, logs), CloudTrail, IAM / KMS / Access Analyzer, VPC fundamentals, EC2; MQTT over TLS 8883, LoRaWAN with ChirpStack on IN865, Node-RED, edge gateways (PUSR USR-M300, N725, BLIIoT BL190, eLT Edge / FAQTIS).

**PLC / PAC Platforms:** Mitsubishi (FX-3U, FX5U, Q-series, L02P, Q04UDV), Beckhoff (CX5020, CX5121, CX8020, CX8090, CX9001, CX9020, CP6706, CP6907), Siemens (S7-1200, S7-1500 TIA Portal, SINAMICS G120), ABB PM581 (CoDeSys), Schneider, Delta (DTB9696), Lingchen (LC1000/1200/1500/1800), Inovance, Allen-Bradley (5069-L320ER), Fanuc CNC (FOCAS, Mazak VCN 530c integration).

**Programming:** Ladder Logic, Structured Text, Function Block Diagram (IEC 61131-3); Python (AWS Lambda).

**Engineering Tools:** TIA Portal, GX Works3, MR Configurator2, CoDeSys V2.3, TwinCAT 2/3, PanelView Plus 7, GT Designer, EPlan.

**Industrial Communication:** Modbus RTU/TCP, Profibus, Profinet, EtherNet/IP, CC-Link, CANopen, EtherCAT, SLMP TCP, FOCAS, Mazatrol / MTConnect.

**Process Control & Field:** Servo and drive integration (AX-5000, SINAMICS, Schneider, Yaskawa, D700), VFD (Danfoss VLT), industrial sensors (Banner, P+F, CONTRINEX, WENGLOR), load cells (GEFRAN, SYSCOM), pneumatic systems (SMC), panel design and FAT.

**Architect Craft:** Multi-tenant platform design, X.509 PKI lifecycle, device provisioning standards, HLD/LLD documentation, trade-off analysis, Architecture Decision Records (ADRs), AWS Well-Architected review, customer-facing presales, junior-engineer mentoring.

**Languages:** English (Proficient), Tamil (Proficient).

---

<div class="page-break"></div>

## Signature Projects

| # | Project | Industry | What's distinct |
|---|---|---|---|
| 00 | [HyperGrid Platform](projects/00-hypergrid-platform.html) | IIoT Platform | 8 tenants · 19 gateways · 89% uptime · built from 0 in 6 months |
| 01 | [Gloster Cables](projects/01-gloster-cables.html) | Wire & cable | 12 gateways across 2 units — land-and-expand proof-point |
| 02 | [Ashok Leyland](projects/02-ashok-leyland.html) | Foundry (OEM) | Hansberg Core Shooter · 100-tag model · process state machine |
| 03 | [HL Mando](projects/03-hl-mando-mazak.html) | Precision CNC | Mazak VCN 530c · Downtime Rules engine · MES foundation |
| 04 | [Ruby Mills](projects/04-ruby-mills-stenter.html) | Textile finishing | 8-chamber Stenter · SET/ACT process control · energy mgmt |
| 05 | [Venus Wires](projects/05-venus-wires.html) | Steel / precision metals | Fifth-vertical proof — platform portability |
| 06 | [Standard Glass](projects/06-standard-glass.html) | Multi-site (off-platform) | Delivered on customer-native stack — architect portability |
| 07 | [Atomsenses LoRaWAN](projects/07-atomsenses-lorawan.html) | Industrial hygiene | IN865 · payload decoding · transport-layer diagnosis |

---

## Cloud Projects (Personal, Hands-on)

### AWS IoT Live Pipeline — PLC Machine → AWS IoT Core → DynamoDB → Live Dashboard
*Nov – Dec 2026 · [github.com/EA000123/aws-iot-live-pipeline](https://github.com/EA000123/aws-iot-live-pipeline)*

- Built an end-to-end pipeline on the AWS Free plan: real PLC/HMI demo rig → PUSR USR-M300 (Node-RED) → MQTT over TLS 8883 → IoT Core → Rules Engine → DynamoDB → Lambda-served live dashboard; ~8,640 messages/day at near-zero cost.
- Implemented device identity with X.509 certificates and least-privilege per-Thing IoT policies; Lambda role limited to `dynamodb:Query` on a single table.
- Added a hot/cold data path (DynamoDB + S3 data lake queried with Athena) and event alerting (IoT Rule → Lambda → SNS → Email + SQS fan-out).
- Operations: CloudWatch alarm on queue backlog → separate ops SNS topic, CloudWatch dashboard, CloudTrail audit of console actions.
- Security hardening: MFA on all admin identities, no long-lived access keys, S3 Block Public Access, public endpoint removed after demo, IAM Access Analyzer (0 external-access findings), encryption at rest, Well-Architected review.

---

<div class="page-break"></div>

## Professional Experience

### Elogic Engineering Services Pvt Ltd (eLT Edge), Hyderabad
**Senior IIoT Solutions Architect** · Oct 2025 – Present

Architecting and delivering end-to-end Industrial IoT solutions for manufacturing and process-industry clients on the HyperGrid multi-tenant platform. Responsibilities span solution architecture, edge gateway configuration, cloud pipeline design (AWS IoT Core, MQTT 8883 / TLS), customer-site deployments, multi-vendor PLC integration, and technical liaison with OEMs.

- Scaled HyperGrid to **8 tenants, 19 production gateways, 5 industries, 89% fleet uptime** in six months.
- Delivered flagship rollouts for Ashok Leyland, HL Mando, Ruby Mills, Venus Wires, and Gloster Cables (1 → 12 gateways across 2 units — land-and-expand proof-point).
- Designed the multi-tenant Client → Deployment → Gateway namespace, 3-topic MQTT pattern with bidirectional commands, and calculation-type taxonomies that model both discrete and continuous manufacturing on a single platform.
- Standardised per-device X.509 provisioning, per-Thing IoT policies, and categorised downtime capture at source.
- Platforms: Mitsubishi FX5U, Siemens S7-1200/1500 (TIA Portal), ABB PM581 (CoDeSys), Delta, Schneider, Fanuc FOCAS, Mazatrol.
- Edge: PUSR USR-M300 / N725, eLT Edge gateways.
- Pursuing AWS SAA-C03 and ISA/IEC 62443 certification tracks.

### Accurate Manpower Services (Deputed to Suzhou Lingchen Acquisition Computer Co., Ltd)
**Senior Application Engineer · Assistant Manager – Lingchen Technology India** · Mar 2025 – Oct 2025

Deputed to Suzhou Lingchen — China-based manufacturer of industrial PCs, motion-axis cards, network cards, IO modules, and PLC products (Lingchen, TOKK, XJC brands). International product training (Suzhou HQ), technical project execution, and customer technical assistance for the India market.

Key engagements: Salcomp (Langkun Machine), Motherson (replacement project with full technical handover + PO), ASM Technologies, Indo MIM, NEST Company, Avantra Automation, Siebener Automation, Ethernal Automation, SFL Hosur, Renovus Vision Automation, Mekhos Technology.

### Gyptechin Engineering Pvt Ltd, Kurinjipadi, Cuddalore
**Senior Project Engineer** · Feb 2022 – Feb 2025

Gypsum-board and building-material machine manufacturing. Designed and developed PLC and HMI control systems for full production-line equipment, translating customer requirements into machine specifications. Led FAT, on-site commissioning, and AMC support across multiple customer plants.

### 369Trokut Automation Pvt Ltd, Ondipudur, Coimbatore
**Senior Project Engineer (Technical Consultant)** · Mar 2020 – Jan 2022

Translated client automation requirements into technical specifications. Risk assessments and safety audits — zero safety incidents during project execution. Trained and mentored junior engineers. Projects: Shafir Production System (Israel, via Gudel India) end-of-line pallet packing with Yaskawa robot; Heritage Foods telescoping conveyor; Schreiber Dynamix Dairies tetra-pack packing with ABB robot and Beckhoff IPC.

### Tirvu India, Narasimhanaickenpalayam, Coimbatore
**Project Engineer (Technical Consultant)** · Feb 2017 – Jan 2020

Projects across Praveen Engineering (Allen-Bradley 5069-L320ER pressing machines), Yazaki India (10× Wiring Technology machines with Beckhoff CP6706 + TwinCAT 3), Cataler India (500 T pressing via Azbil), Mahima Fibers (Auto Cone Packing with CX5121 + Schneider servo via CANopen), Ommi Forge (200 T forging), plus modifications and retrofits for WABCO, Yamaha, Royal Enfield, 3M, Delphi TVS, Indo Technology.

### Kanitech Solutions, HSR Layout, Bengaluru
**Project Engineer** · 2015 – 2017

Projects: Toyota Kirloskar 4× AGVs (Q-CPU + 4 Fx-CPU, Wi-Fi), IFB Industries 700 T press, Toyota Kirloskar Auto Parts compressor control (24× D700 drives via Modbus), OTIS Elevator switch-door testing, Strides Double Cone Blender, Mayur Graphics Offset Printing (38 motors via CC-Link).

### Vamtec Machines & Automation Pvt Ltd, Chennai
**Application Engineer** · Sep 2014 – Jul 2015

Projects: WABCO F15 Assembly Line (14 stations, Beckhoff CX5020/CX9001 + AX-5000 servo), Sulzer Friction Systems Grit Blast (CX-8090), WABCO BMW 35UP Assembly (CX9020/CX8020), SONA India Shaft Pulling (Mitsubishi FX-3U).

---

## Certifications & Learning

- **AWS Certified Cloud Practitioner (CLF-C02)** — in preparation
- **AWS Certified Solutions Architect – Associate (SAA-C03)** — in preparation
- **ISA/IEC 62443 Cybersecurity Fundamentals** — self-study / planned
- **Vendor training completed:** Siemens TIA Portal, Mitsubishi GX Works3, Beckhoff TwinCAT

Self-directed **Senior IIoT Architect 12-module roadmap** in progress — reference architecture, OPC UA / Sparkplug B, connectivity & networking, MQTT depth, edge computing, cloud IoT platforms, time-series analytics, AI/ML & digital twins, OT security, architecture patterns at scale, Industry 4.0 use cases, FinOps / architect mindset. Modules 01–03 completed with ADR-level write-ups mapped to live customer projects.

**AWS hands-on programme (completed):** Foundations · IAM (MFA, least privilege) · EC2 · S3 · VPC · DynamoDB · AWS IoT Core · SNS / SQS / Lambda · S3 data lake + Athena · live PLC-to-cloud pipeline · CloudWatch alarms & dashboards · CloudTrail · KMS / Access Analyzer · Well-Architected Framework. [See the full AWS roadmap](learning/aws-roadmap.html).

---

## Education

**Bachelor of Engineering — Electronics & Instrumentation Engineering**
Madha Engineering College, Chennai · 2009 – 2013

---

## Personal

Gender: Male · Nationality: Indian · Date of Birth: 20 December 1990 · Marital Status: Married

**Open to roles in India, Germany (OPC UA / IEC 62443 / Azure IoT markets), and the Gulf (AWS / multi-site rollouts).**

---

<small>Living portfolio — HTML + PDF auto-built from markdown via [GitHub Actions](https://github.com/EA000123/My-Portfolio/actions). Last build at the top of this page. Case studies updated as new HyperGrid tenants onboard.</small>
