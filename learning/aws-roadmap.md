# AWS Learning Roadmap — Phases 0–10 complete

[← Back to home](../index.html)

Hands-on AWS programme toward Senior IoT Solutions Architect, built around real industrial use cases. Every phase was done in the console on the AWS Free plan (region `ap-south-1`, Mumbai) with a zero-spend budget.

**Certification path:** AWS Certified Cloud Practitioner (CLF-C02) → AWS Certified Solutions Architect – Associate (SAA-C03), both in preparation.

## Progress

| Phase | Topic | What I built | Status |
|---|---|---|---|
| 0 | Foundations | Account, Free plan, region, zero-spend budget | Done |
| 1 | IAM | Root MFA, admin user and group, least-privilege policies | Done |
| 2 | EC2 | t3.micro, key pair, security group, Apache web page | Done |
| 3 | S3 | Buckets, storage classes, static website, bucket policy | Done |
| 4 | VPC | `10.0.0.0/16`, public and private subnets, internet gateway, route tables | Done |
| 5 | Databases | DynamoDB table with partition and sort key, Scan vs Query, RDS concepts | Done |
| 6 | AWS IoT Core | Thing, X.509 certificate, IoT policy, MQTT test client, Rules Engine to DynamoDB | Done |
| 7 | Integration | SNS, SQS, Lambda event pipeline | Done |
| 8 | Data and analytics | S3 data lake queried with Athena | Done |
| 8.5 | Live demo | Real PLC machine to AWS to live dashboard ([case study](../projects/aws-iot-live-pipeline.html)) | Done |
| 9 | Monitoring | CloudWatch alarm and dashboard, CloudTrail | Done |
| 10 | Security | MFA, credential report, Access Analyzer, KMS, Well-Architected review | Done |

## Skills gained

- Device identity and secure ingestion: X.509, per-Thing policies, MQTT over TLS, IoT Rules Engine
- Serverless and messaging: Lambda, SNS, SQS, dead-letter queues
- Data: DynamoDB data modelling, S3 data lake, Athena
- Operations: CloudWatch alarms and dashboards, CloudTrail auditing
- Security: IAM least privilege, MFA, Access Analyzer, encryption at rest and in transit, KMS lifecycle
- Architecture: Well-Architected six pillars and the shared responsibility model

## Next

1. SAA-C03 exam practice (scenario questions with explanations)
2. Industrial AI agent on Amazon Bedrock with LangGraph
3. ISA/IEC 62443 mapping for IoT security

Source for the pipeline: [github.com/EA000123/aws-iot-live-pipeline](https://github.com/EA000123/aws-iot-live-pipeline)
