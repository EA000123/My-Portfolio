# 2026-10-09 — AWS CLF-C02 Phase 6 complete (AWS IoT Core)

Hit the big milestone on the AWS CLF-C02 track: full MQTT → IoT Core → Rules Engine → DynamoDB pipeline live and verified end-to-end.

## What's done (hands-on)

- **Phase 0** Foundations — account, Mumbai region, zero-spend budget
- **Phase 1** IAM — Root MFA, `ea-admin` user, Admin group
- **Phase 2** EC2 — `t3.micro` with Apache (httpd) webpage hosted live
- **Phase 3** S3 — static website hosting + custom bucket policy JSON
- **Phase 4** VPC — `10.0.0.0/16`, public + private subnets across 2 AZs, IGW routed
- **Phase 5** Databases — DynamoDB `SensorData` table, Scan vs Query practiced
- **Phase 6** AWS IoT Core ⭐ — Thing `my-first-sensor`, X.509 cert, IoT policy, MQTT publish/subscribe on `factory/machine1/temperature`, Rule `SensorToDynamoDB` auto-storing messages

## Debug of the day

CloudWatch DEBUG + Live tail revealed a `timestamp()` type mismatch — Rule was writing it as a number, DynamoDB expected a String key. Fixed by publishing timestamp as a String from the device-side payload.

## Next (Phase 7)

Integration & Serverless — Lambda, SNS, SQS, API Gateway, EventBridge. Extending the IoT pipeline to trigger temperature-threshold SNS alerts and Lambda-based payload transformations.

## Cost status

All resources kept running (VPC + DynamoDB + IoT Thing/Rule — all idle ≈ zero). EC2 stopped between sessions. CloudWatch IoT logging disabled after practice.

~65% of the CLF-C02 foundations complete.
