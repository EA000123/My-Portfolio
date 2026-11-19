# AWS Learning Roadmap → Senior IoT Solutions Architect

**Goal:** Master AWS from fundamentals to IoT-architect level, backed by hands-on console practice.
**Certification path:** AWS Certified Cloud Practitioner (**CLF-C02**) → AWS Certified Solutions Architect – Associate (**SAA-C03**)
**Approach:** Bilingual notes (English + Tamil), console practice on every service, real IoT pipeline built end-to-end.

**Current status: ~65% foundations complete.** Full MQTT → IoT Core → Rule → DynamoDB pipeline live and verified.

---

## Progress at a glance

| Phase | Topic | Status |
|---|---|---|
| 0 | Foundations (account, region, budget) | ✅ Done |
| 1 | **IAM** — Security & Identity | ✅ Done |
| 2 | **EC2** — Cloud servers | ✅ Done |
| 3 | **S3** — Storage | ✅ Done |
| 4 | **VPC** — Networking | ✅ Done |
| 5 | **Databases** (RDS, DynamoDB) | ✅ Done |
| 6 | **AWS IoT Core** ⭐ | ✅ Done — full pipeline live |
| 7 | Integration & Serverless (Lambda, SNS, SQS, API Gateway, EventBridge) | 🔄 Next |
| 8 | Data & Analytics (Kinesis, Timestream, Athena, QuickSight) | ⬜ Pending |
| 9 | Monitoring (CloudWatch, CloudTrail) | ⬜ Pending |
| 10 | Security & Well-Architected Framework (6 pillars) | ⬜ Pending |

---

## ✅ Phase 0 — Foundations

- AWS account created and activated on the Free Plan
- Region set to Mumbai (`ap-south-1`)
- Zero-spend budget alert configured

## ✅ Phase 1 — IAM (Security & Identity)

- Core concepts: Users, Groups, Policies, Roles
- Root account secured with MFA
- IAM admin user `ea-admin` created, placed in an Admin group with `AdministratorAccess`

## ✅ Phase 2 — EC2 (Cloud Servers)

- AMI, Instance Type, Key Pair, Security Group, EBS — hands-on
- Launched `t3.micro` ("My First AWS PC"), SSH via Instance Connect
- Apache (httpd) webpage hosted and verified live
- Security-group troubleshooting; Stop/Start lifecycle practiced

## ✅ Phase 3 — S3 (Storage)

- Bucket + Object model; globally unique names; 11-nines durability
- Storage Classes compared; default private by design
- Static website hosting live; Bucket Policy JSON authored by hand

## ✅ Phase 4 — VPC (Networking)

- Custom VPC `10.0.0.0/16` with public + private subnets across 2 AZs
- Internet Gateway attached; Route Tables for public/private decided by `0.0.0.0/0 → IGW`
- NAT = None (cost control)

## ✅ Phase 5 — Databases

- SQL (RDS) vs NoSQL (DynamoDB) decision model
- DynamoDB table `SensorData` created with Partition key `device_id` + Sort key `timestamp`
- Items created; **Scan vs Query** compared (Query ⚡ cheaper, O(log n))
- On-demand idle cost ≈ zero — fit for IoT workloads

## ✅ Phase 6 — AWS IoT Core ⭐ (full pipeline live)

- IoT Core as a managed MQTT broker; Thing `my-first-sensor` registered
- X.509 certificate (device digital ID) attached + IoT Policy `my-iot-policy`
- MQTT test client — publish/subscribe on `factory/machine1/temperature`
- **Rules Engine rule `SensorToDynamoDB`** routes incoming MQTT messages to DynamoDB
- **End-to-end live:** Device → MQTT → IoT Core → Rule → DynamoDB (message M003 auto-arrived in table)
- CloudWatch debugging — DEBUG logs + Live tail — isolated a `timestamp()` type mismatch (number vs String-key); fixed by publishing timestamp as a string
- Logging disabled after practice (cost control); IoT / Thing / Rule kept running (idle ≈ zero)

## 🔄 Phase 7 — Integration & Serverless (next)

- **Lambda** (serverless functions)
- **SNS** (alerts / notifications)
- **SQS** (queue decoupling)
- **API Gateway** (REST APIs for IoT)
- **EventBridge** (event-driven pipelines)

Planned IoT extension: temperature-threshold → SNS alert, Lambda for payload transformation — extends the existing MQTT → IoT Core pipeline.

## ⬜ Coming up

- **Phase 8 — Data & Analytics:** Kinesis, Timestream (sensor time-series), Athena, QuickSight
- **Phase 9 — Monitoring:** CloudWatch (already touched), CloudTrail
- **Phase 10 — Security & Well-Architected:** AWS Well-Architected Framework (6 pillars)

---

## IoT Architect angle — how each service maps to the day job

| AWS service | Direct IoT use |
|---|---|
| IAM | Device + service least-privilege access |
| EC2 | Edge/gateway Linux servers, dashboard hosts |
| S3 | Sensor data lake, logs, reports, backups |
| VPC | Public dashboards vs private databases, segmentation |
| DynamoDB | Device state and sensor-reading store |
| IoT Core | Device → cloud MQTT bridge (built end-to-end ✅) |
| Lambda + Analytics (next) | Data processing pipelines, alerting |

This OT + Cloud combination is what distinguishes a Senior IoT Solutions Architect from either a pure OT integrator or a pure cloud engineer.

---

## Live-practice resource inventory (cost status)

| Resource | Status | Note |
|---|---|---|
| VPC `ea-vpc` | ✅ Keep | No charge (NAT = None) |
| EC2 "My First AWS PC" | ⏸ Keep stopped between sessions | Compute idle = free |
| S3 `ea-first-bucket-2026` | ✅ Keep | Negligible |
| DynamoDB `SensorData` | ✅ Keep | On-demand idle ≈ zero |
| IoT Core: Thing `my-first-sensor` + Rule `SensorToDynamoDB` | ✅ Keep | Idle ≈ zero |
| CloudWatch IoT logging | ✅ Disabled after practice | Cost control |

---

*Last update: Phase 6 (AWS IoT Core) complete — full MQTT → IoT Core → Rule → DynamoDB pipeline live. Next: Phase 7 — Integration & Serverless.*
