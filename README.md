# AWS Certified Developer Associate (DVA-C02) — Complete Study Guide

> **Target Score: 1000/1000** | Exam Code: DVA-C02 | Format: 65 questions, 130 minutes

---

## Exam Domain Breakdown

| Domain | Weight | Topics |
|--------|--------|--------|
| 1. Development with AWS Services | 32% | Lambda, API Gateway, DynamoDB, S3, SQS, SNS, Kinesis, Step Functions |
| 2. Security | 26% | IAM, Cognito, KMS, Secrets Manager, STS |
| 3. Deployment | 24% | Elastic Beanstalk, ECS, CodeDeploy, CodePipeline, CloudFormation, SAM |
| 4. Troubleshooting & Optimization | 18% | CloudWatch, X-Ray, CloudTrail, performance tuning |

---

## Study Guide Index

### Core Infrastructure
- [01 — IAM (Identity & Access Management)](./01-IAM/iam.md)
- [02 — EC2 (Elastic Compute Cloud)](./02-EC2/ec2.md)
- [03 — VPC (Virtual Private Cloud)](./03-VPC/vpc.md)

### Storage
- [04 — S3 (Simple Storage Service)](./04-S3/s3.md)
- [05 — EBS, EFS & Storage Gateway](./05-Storage/storage.md)

### Databases
- [06 — DynamoDB](./06-DynamoDB/dynamodb.md)
- [07 — RDS & Aurora](./07-RDS/rds.md)
- [08 — ElastiCache (Redis & Memcached)](./08-ElastiCache/elasticache.md)

### Serverless & Compute
- [09 — Lambda](./09-Lambda/lambda.md)
- [10 — API Gateway](./10-API-Gateway/api-gateway.md)
- [11 — ECS, ECR & EKS](./11-ECS-ECR/ecs-ecr.md)
- [12 — Elastic Beanstalk](./12-Elastic-Beanstalk/elastic-beanstalk.md)

### Messaging & Events
- [13 — SQS (Simple Queue Service)](./13-SQS/sqs.md)
- [14 — SNS (Simple Notification Service)](./14-SNS/sns.md)
- [15 — Kinesis](./15-Kinesis/kinesis.md)
- [16 — EventBridge](./16-EventBridge/eventbridge.md)
- [17 — Step Functions](./17-Step-Functions/step-functions.md)

### Security
- [18 — KMS & Encryption](./18-KMS/kms.md)
- [19 — Cognito](./19-Cognito/cognito.md)
- [20 — Secrets Manager & Parameter Store](./20-Secrets/secrets.md)

### Networking & CDN
- [21 — CloudFront & Route 53](./21-CloudFront/cloudfront.md)

### Developer Tools & CI/CD
- [22 — CodeCommit, CodeBuild, CodeDeploy, CodePipeline](./22-CICD/cicd.md)
- [23 — CloudFormation](./23-CloudFormation/cloudformation.md)
- [24 — SAM (Serverless Application Model)](./24-SAM/sam.md)
- [25 — CDK (Cloud Development Kit)](./25-CDK/cdk.md)

### Monitoring & Observability
- [26 — CloudWatch, X-Ray & CloudTrail](./26-Monitoring/monitoring.md)

### Advanced Services
- [27 — AppSync & Amplify](./27-AppSync/appsync.md)

---

## Quick Revision Cheatsheet

### Encryption Patterns
| Where | At Rest | In Transit |
|-------|---------|------------|
| S3 | SSE-S3, SSE-KMS, SSE-C | HTTPS/TLS |
| RDS | KMS | SSL |
| DynamoDB | KMS | TLS |
| EBS | KMS | N/A |

### Deployment Types
| Service | Rolling | Blue/Green | Canary |
|---------|---------|------------|--------|
| Elastic Beanstalk | Yes | Yes | No |
| CodeDeploy (EC2) | Yes | Yes | No |
| CodeDeploy (Lambda) | N/A | Yes | Yes |
| ECS | Yes | Yes | No |

### Serverless Stack (Most Common Exam Pattern)
```
Client → CloudFront → API Gateway → Lambda → DynamoDB
                                  ↓
                              SQS/SNS/EventBridge
```

### Performance Numbers to Remember
- Lambda: max 15 min timeout, 10GB memory, 1000 concurrent default
- SQS: standard max 256KB msg, 14-day retention, 12hr visibility timeout
- DynamoDB: 400KB item limit, partition key = 10GB limit per value
- S3: 5TB max object, multipart for >100MB, presigned URL max 7 days (SigV4)
- API Gateway: 29s timeout (can't change), 10MB payload limit

---

## Exam Strategy
1. **Read every option** — AWS questions often have 2 "correct" answers but one is MORE correct
2. **Cost + Simplicity** wins in serverless questions
3. **Managed > Self-managed** unless the question asks for specific control
4. **Security**: always use IAM roles over access keys, KMS over manual encryption
5. **Decoupling**: when you see "tight coupling" problem → SQS/SNS/EventBridge
