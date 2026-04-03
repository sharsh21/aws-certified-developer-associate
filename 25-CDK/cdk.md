# CDK — Cloud Development Kit

## What Is It?
CDK lets you define AWS infrastructure using **real programming languages** (TypeScript, Python, Java, C#, Go) instead of YAML/JSON. CDK synthesizes to CloudFormation under the hood.

**Real-World**: A developer comfortable with Python can define their entire AWS infrastructure in Python — with IDE autocomplete, type checking, loops, functions, and object-oriented design. No YAML.

---

## CDK vs CloudFormation vs SAM

| Tool | Language | Best for |
|------|---------|---------|
| CloudFormation | YAML/JSON | Any AWS resource, mature tooling |
| SAM | YAML (shorthand CF) | Serverless (Lambda, API GW, DynamoDB) |
| CDK | Python/TypeScript/Java/C# | Large infrastructure, reusable components |

CDK = CloudFormation on steroids. More expressive, less repetition.

---

## Core Concepts

```
CDK App
└── Stack (= one CloudFormation stack)
    └── Constructs (= AWS resources + logical groupings)
        ├── L1: CloudFormation resources (1:1 mapping)
        ├── L2: Opinionated AWS resources (sane defaults)
        └── L3: Patterns (multiple resources composing a solution)
```

### Construct Levels

**L1 (Cfn - CloudFormation)**: Direct CloudFormation, every property explicit
```python
from aws_cdk import aws_s3 as s3_cfn

# L1 - full control, verbose
bucket = s3_cfn.CfnBucket(self, "MyBucket",
    bucket_name="my-bucket",
    versioning_configuration=s3_cfn.CfnBucket.VersioningConfigurationProperty(
        status="Enabled"
    )
)
```

**L2 (Standard constructs)**: AWS SDK-style, smart defaults
```python
from aws_cdk import aws_s3 as s3

# L2 - clean, opinionated
bucket = s3.Bucket(self, "MyBucket",
    versioned=True,
    encryption=s3.BucketEncryption.KMS_MANAGED,
    block_public_access=s3.BlockPublicAccess.BLOCK_ALL,
    removal_policy=RemovalPolicy.DESTROY
)
```

**L3 (Patterns)**: Entire solutions in one construct
```python
from aws_cdk.aws_ecs_patterns import ApplicationLoadBalancedFargateService

# L3 - entire ALB + ECS + Fargate setup in ~10 lines
service = ApplicationLoadBalancedFargateService(self, "Service",
    cluster=cluster,
    cpu=256,
    desired_count=2,
    task_image_options=ApplicationLoadBalancedTaskImageOptions(
        image=ecs.ContainerImage.from_ecr_repository(repo)
    ),
    memory_limit_mib=512,
    public_load_balancer=True
)
```

---

## CDK App Example (Python)

```python
import aws_cdk as cdk
from aws_cdk import (
    Stack, Duration, RemovalPolicy,
    aws_lambda as lambda_,
    aws_apigateway as apigw,
    aws_dynamodb as dynamodb,
    aws_sqs as sqs,
)
from constructs import Construct

class OrdersStack(Stack):
    def __init__(self, scope: Construct, construct_id: str, env_name: str, **kwargs):
        super().__init__(scope, construct_id, **kwargs)

        # DynamoDB Table
        table = dynamodb.Table(self, "OrdersTable",
            table_name=f"orders-{env_name}",
            partition_key=dynamodb.Attribute(
                name="orderId",
                type=dynamodb.AttributeType.STRING
            ),
            billing_mode=dynamodb.BillingMode.PAY_PER_REQUEST,
            removal_policy=RemovalPolicy.DESTROY,
            stream=dynamodb.StreamViewType.NEW_AND_OLD_IMAGES
        )

        # SQS Queue + DLQ
        dlq = sqs.Queue(self, "OrderDLQ",
            queue_name=f"orders-dlq-{env_name}",
            retention_period=Duration.days(14)
        )

        queue = sqs.Queue(self, "OrderQueue",
            queue_name=f"orders-{env_name}",
            visibility_timeout=Duration.seconds(300),
            dead_letter_queue=sqs.DeadLetterQueue(
                max_receive_count=3,
                queue=dlq
            )
        )

        # Lambda Function
        handler = lambda_.Function(self, "OrderHandler",
            runtime=lambda_.Runtime.PYTHON_3_12,
            code=lambda_.Code.from_asset("src/orders"),
            handler="handler.lambda_handler",
            timeout=Duration.minutes(5),
            environment={
                "TABLE_NAME": table.table_name,
                "QUEUE_URL": queue.queue_url,
                "ENV": env_name
            },
            tracing=lambda_.Tracing.ACTIVE  # X-Ray
        )

        # Grant permissions (CDK generates IAM policies automatically)
        table.grant_read_write_data(handler)
        queue.grant_send_messages(handler)

        # API Gateway
        api = apigw.RestApi(self, "OrdersApi",
            rest_api_name=f"orders-api-{env_name}",
            default_cors_preflight_options=apigw.CorsOptions(
                allow_origins=apigw.Cors.ALL_ORIGINS
            )
        )

        orders = api.root.add_resource("orders")
        orders.add_method("GET", apigw.LambdaIntegration(handler))
        orders.add_method("POST", apigw.LambdaIntegration(handler))

        # Output
        cdk.CfnOutput(self, "ApiUrl", value=api.url)
        cdk.CfnOutput(self, "TableName", value=table.table_name)


# app.py
app = cdk.App()

OrdersStack(app, "OrdersDev",
    env_name="dev",
    env=cdk.Environment(account="123456789", region="us-east-1")
)

OrdersStack(app, "OrdersProd",
    env_name="prod",
    env=cdk.Environment(account="987654321", region="us-east-1")
)

app.synth()
```

---

## CDK CLI Commands

```bash
# Bootstrap account (first time - creates CDK infrastructure bucket)
cdk bootstrap aws://123456789/us-east-1

# Synthesize (generate CloudFormation template)
cdk synth

# See what will change (like CloudFormation Change Set)
cdk diff

# Deploy
cdk deploy

# Deploy specific stack
cdk deploy OrdersProd

# Destroy
cdk destroy

# List stacks
cdk list

# Generate TypeScript project
cdk init app --language typescript

# Show CloudFormation template
cdk synth > template.yaml
```

---

## CDK Constructs Library

CDK has constructs for everything:

```python
# S3 + Lambda notification
from aws_cdk.aws_s3_notifications import LambdaDestination

bucket.add_event_notification(
    s3.EventType.OBJECT_CREATED,
    LambdaDestination(handler),
    s3.NotificationKeyFilter(prefix="uploads/", suffix=".jpg")
)

# Lambda + SQS Event Source
from aws_cdk.aws_lambda_event_sources import SqsEventSource

handler.add_event_source(SqsEventSource(queue,
    batch_size=10,
    report_batch_item_failures=True
))

# Lambda + DynamoDB Stream
from aws_cdk.aws_lambda_event_sources import DynamoEventSource

handler.add_event_source(DynamoEventSource(table,
    starting_position=lambda_.StartingPosition.LATEST,
    batch_size=100
))
```

---

## CDK Aspects (Compliance at Scale)

Apply checks or modifications to all constructs in a scope:

```python
from aws_cdk import Aspects, IAspect
import jsii

@jsii.implements(IAspect)
class BucketEncryptionEnforcer:
    def visit(self, node):
        if isinstance(node, s3.Bucket):
            if node.encryption == s3.BucketEncryption.UNENCRYPTED:
                node.node.add_error("All S3 buckets must be encrypted!")

# Apply to entire app
Aspects.of(app).add(BucketEncryptionEnforcer())
```

**Real-World**: Enforce tagging, encryption, or naming conventions across all stacks automatically.

---

## Good Practices

| Practice | Reason |
|----------|--------|
| Use L2/L3 constructs (not L1 CfnXxx) | Less code, smart defaults, auto-grants |
| Use `grant_*` methods for IAM | CDK generates correct least-privilege policies |
| Separate stacks by lifecycle | DB stack (stable) vs App stack (frequently deployed) |
| Use CDK context for environment config | `cdk.json` context values per environment |
| Run `cdk diff` before `cdk deploy` | Avoid surprises in production |

---

## Exam Tips

1. **CDK synthesizes to CloudFormation** — all the CloudFormation rules apply.
2. **CDK Bootstrap**: creates S3 bucket for assets and ECR repo. Required once per account/region.
3. **CDK Aspects**: modify or validate all constructs (like compliance checks).
4. **CDK is NOT SAM** — SAM is specifically for serverless. CDK is for any infrastructure.
5. **`grant_*` methods**: `table.grant_read_data(fn)` adds the minimum necessary DynamoDB permissions to `fn`'s role.
