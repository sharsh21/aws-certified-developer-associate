# Elastic Beanstalk — Platform as a Service

## What Is It?
Elastic Beanstalk is **PaaS for web apps**. You upload your code; Beanstalk handles provisioning EC2, Load Balancers, Auto Scaling, RDS, CloudWatch, and deployments. You focus on code, not infrastructure.

**Real-World**: A Django web app team deploys to Beanstalk. They just run `eb deploy`. Beanstalk handles EC2 Auto Scaling, rolling deploys, and health monitoring. Team doesn't manage a single server.

---

## Core Concepts

```
Beanstalk Application (logical container)
├── Environment 1: production  (EC2 ASG + ALB)
├── Environment 2: staging    (EC2 ASG + ALB)
└── Environment 3: dev        (single EC2)
```

- **Application**: collection of environments and versions
- **Application Version**: specific deployable code artifact
- **Environment**: running instance of your app (web server or worker)

### Environment Tiers

| Tier | Use for | Components |
|------|---------|-----------|
| **Web Server** | HTTP requests | EC2 + ALB/NLB + ASG |
| **Worker** | Background processing | EC2 + SQS + daemon |

**Worker tier**: SQS daemon reads messages and POST to your app's `/` endpoint. Perfect for async job processing.

---

## Supported Platforms

- Python, Node.js, Ruby, PHP, Java SE, Tomcat, .NET, Go
- Docker (single container)
- Docker (multi-container via ECS)
- Custom platforms (Packer)

---

## Deployment Policies

| Policy | How it works | Downtime | Speed | Cost |
|--------|-------------|---------|-------|------|
| **All at once** | Deploy to all at same time | Brief downtime | Fastest | No extra cost |
| **Rolling** | Deploy to N instances at a time | Reduced capacity | Medium | No extra cost |
| **Rolling with additional batch** | Launch new instances first, then roll | No reduced capacity | Slower | Small extra cost |
| **Immutable** | Launch new ASG, swap when healthy | Zero downtime | Slowest | 2x instances briefly |
| **Blue/Green** | New environment, swap DNS | Zero downtime | Slowest | 2x cost during swap |
| **Traffic splitting (canary)** | Send % to new version | Zero downtime | Medium | 2x cost briefly |

### Choosing the Right Strategy

```
Dev/Test environment → All at once (fast, downtime acceptable)
Production (can tolerate slight degradation) → Rolling
Production (no capacity reduction) → Rolling with additional batch
Production (zero risk) → Immutable or Blue/Green
Critical API (canary testing) → Traffic splitting
```

---

## Blue/Green Deployment in Beanstalk

```
Blue: my-app.us-east-1.elasticbeanstalk.com (current production)
Green: my-app-green.us-east-1.elasticbeanstalk.com (new version)

Test green → Swap URLs (Route 53 CNAME swap or Beanstalk "Swap URLs")
→ Green becomes production
→ Keep blue for instant rollback
```

**Note**: Beanstalk Blue/Green is a **manual process** — not automated like CodeDeploy Blue/Green.

---

## .ebextensions — Customization

The `.ebextensions/` folder in your app root contains config files (YAML/JSON with `.config` extension):

```yaml
# .ebextensions/01-packages.config
packages:
  yum:
    git: []
    postgresql-devel: []

# .ebextensions/02-environment.config
option_settings:
  aws:autoscaling:asg:
    MinSize: 2
    MaxSize: 10
  aws:autoscaling:trigger:
    MeasureName: CPUUtilization
    Threshold: 70
  aws:elasticbeanstalk:environment:
    ServiceRole: aws-elasticbeanstalk-service-role
  aws:elasticbeanstalk:application:environment:
    DB_HOST: my-db.cluster.us-east-1.rds.amazonaws.com
    
# .ebextensions/03-rds.config
Resources:
  AWSEBSecurityGroupIngress:
    Type: AWS::EC2::SecurityGroupIngress
    Properties:
      GroupId: {"Fn::GetAtt": ["AWSEBSecurityGroup", "GroupId"]}
      IpProtocol: tcp
      ToPort: 5432
      FromPort: 5432
      SourceSecurityGroupId: {"Fn::GetAtt": ["AWSEBRDSSecurityGroup", "GroupId"]}

commands:
  01_migrate:
    command: python manage.py migrate
    leader_only: true  # Run on only one instance (prevents race condition)
```

### Hooks and Container Commands
```yaml
# .ebextensions/hooks.config
container_commands:
  01_collectstatic:
    command: python manage.py collectstatic --noinput
    leader_only: true
  02_migrate:
    command: python manage.py migrate
    leader_only: true   # Only run on one instance during rolling deploy
```

---

## Beanstalk + RDS

**Option 1: RDS inside Beanstalk** (Development only!)
- RDS tied to environment lifecycle
- DELETE environment = DELETE database
- DO NOT USE FOR PRODUCTION

**Option 2: External RDS** (Production)
- Create RDS independently
- Pass connection string via environment variables
- RDS survives environment deletion/recreation

```yaml
# .ebextensions/db-conn.config
option_settings:
  aws:elasticbeanstalk:application:environment:
    DB_HOST: my-prod-db.cluster.rds.amazonaws.com
    DB_NAME: myapp
    DB_USER: admin
    DB_PASSWORD: "{{resolve:secretsmanager:prod/db-password}}"
```

---

## Saved Configurations

Save an environment's current settings as a named template:

```bash
# Save current config
eb config save my-config --cfg production-v2

# Apply to new environment  
eb create new-env --cfg production-v2
```

Stored in S3. Use to replicate production config exactly.

---

## .platform Folder (Amazon Linux 2)

For Amazon Linux 2 Beanstalk, hooks are placed in `.platform/`:

```
.platform/
├── configd/
│   └── 00_nginx_custom.conf   # Nginx config
├── hooks/
│   ├── prebuild/
│   │   └── 01_install_deps.sh
│   ├── predeploy/
│   │   └── 01_run_migrations.sh
│   └── postdeploy/
│       └── 01_warmup.sh
└── nginx/
    └── conf.d/
        └── proxy.conf
```

---

## CLI Commands

```bash
# Install EB CLI
pip install awsebcli

# Initialize
eb init my-app --platform python-3.8 --region us-east-1

# Create environment
eb create production --single  # or --elb-type application

# Deploy
eb deploy

# Check status
eb status
eb health

# View logs
eb logs

# SSH into instance
eb ssh

# Open app in browser
eb open

# Scale
eb scale 3  # set to 3 instances

# Swap environment URLs (Blue/Green swap)
eb swap blue-env --destination_name green-env
```

---

## Good Practices

| Practice | Reason |
|----------|--------|
| Use external RDS (not embedded) | Database survives environment termination |
| Use Immutable or Blue/Green for production | Zero-downtime deployments |
| Use `leader_only: true` for DB migrations | Prevents duplicate migrations during rolling deploy |
| Use `.ebextensions` for configuration | Infrastructure as code |
| Store app versions in S3 | Rollback capability |
| Use Saved Configurations | Reproducible environments |
| Never use "All at once" in production | Causes downtime |

---

## Bad Practices

| Anti-Pattern | Impact | Fix |
|-------------|--------|-----|
| RDS inside Beanstalk for production | DB deleted when env is deleted | Use external RDS |
| All at once in production | Downtime | Use Rolling or Immutable |
| Running DB migrations on all instances | Race conditions, duplicate migrations | Use `leader_only: true` |
| Hardcoding secrets in app code | Security breach | Use environment variables → Secrets Manager |

---

## Exam Tips

1. **Worker tier + SQS**: Beanstalk worker reads SQS and calls your app at `/`. SQS daemon handles polling.
2. **Blue/Green in Beanstalk**: DNS/URL swap — different from CodeDeploy Blue/Green.
3. **Immutable deployment**: safest. Creates new instances, if fails → termination with no impact.
4. **`.ebextensions`**: YAML config, runs during deployment. Must be in root of archive.
5. **`leader_only: true`**: ensures command runs on ONE instance only during rolling deploys.
6. **Beanstalk stores app versions in S3**: limited to 1,000 versions per application.
7. **Traffic splitting**: newer feature, like canary deployments with % traffic.

---

## Common Exam Scenarios

**Q: Beanstalk deployment should have zero downtime and easy rollback?**
→ Use **Immutable** deployment (or Blue/Green).

**Q: DB migrations should run once, not on every instance during rolling deploy?**
→ Use `container_commands` with `leader_only: true`.

**Q: Background processing for a Beanstalk web app?**
→ Create a **Worker tier** environment — it reads from SQS automatically.

**Q: Production RDS must survive if Beanstalk environment is deleted?**
→ Create **external RDS** (not embedded in Beanstalk). Pass connection as env variables.
