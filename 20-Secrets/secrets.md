# Secrets Manager & Parameter Store

## Secrets Manager

### What Is It?
Fully managed service to store, rotate, and retrieve secrets (DB passwords, API keys, OAuth tokens).

### Key Features
- **Auto-rotation**: Lambda rotates secrets on schedule
- KMS encryption mandatory
- Cross-account access via resource policy
- Versions: AWSCURRENT (live), AWSPREVIOUS (last rotated), AWSPENDING (during rotation)

### Usage in Lambda
```python
import boto3
import json

# Cache at init time (not per invocation)
_secret_cache = {}

def get_secret(secret_name):
    if secret_name not in _secret_cache:
        client = boto3.client('secretsmanager')
        response = client.get_secret_value(SecretId=secret_name)
        _secret_cache[secret_name] = json.loads(response['SecretString'])
    return _secret_cache[secret_name]

def handler(event, context):
    creds = get_secret('prod/db/credentials')
    # creds = {'username': 'admin', 'password': 'xyz', 'host': 'db.cluster...'}
```

### Auto-Rotation
```
Rotation Schedule: every 30 days
Rotation Lambda: 4 steps
  1. createSecret: generate new secret, store as AWSPENDING
  2. setSecret: update DB with new password
  3. testSecret: verify new credentials work
  4. finishSecret: mark AWSPENDING → AWSCURRENT
```

### RDS Integration
```python
# Built-in rotation for RDS, Redshift, DocumentDB
aws secretsmanager rotate-secret \
  --secret-id prod/rds/password \
  --rotation-lambda-arn arn:aws:lambda:...:SecretsManagerRDSMySQLRotation \
  --rotation-rules AutomaticallyAfterDays=30
```

---

## Parameter Store (SSM)

### Types
| Type | Encryption | Max Size | Cost |
|------|-----------|---------|------|
| String | No | 4KB (standard) / 8KB (advanced) | Free |
| StringList | No | 4KB | Free |
| SecureString | Yes (KMS) | 4KB | Free standard / charged advanced |

### Hierarchy (Most Important Feature)
```
/app/prod/database/host        → "db.cluster.us-east-1.rds.amazonaws.com"
/app/prod/database/password    → (SecureString) "super_secret"
/app/prod/database/port        → "5432"
/app/staging/database/host     → "staging-db.rds.amazonaws.com"

# Retrieve entire path
GetParametersByPath("/app/prod/database/")
→ All 3 values in one call
```

### Usage in Lambda
```python
import boto3
import os

ssm = boto3.client('ssm')
env = os.environ.get('ENVIRONMENT', 'prod')

# Get single parameter
def get_param(name):
    response = ssm.get_parameter(
        Name=f'/app/{env}/{name}',
        WithDecryption=True  # Required for SecureString
    )
    return response['Parameter']['Value']

# Get all app config at once
def get_app_config():
    response = ssm.get_parameters_by_path(
        Path=f'/app/{env}/',
        Recursive=True,
        WithDecryption=True
    )
    return {p['Name'].split('/')[-1]: p['Value'] for p in response['Parameters']}
```

---

## Secrets Manager vs Parameter Store — Decision Guide

| Use Secrets Manager when: | Use Parameter Store when: |
|--------------------------|--------------------------|
| DB passwords needing rotation | App config (API endpoints, feature flags) |
| Third-party API keys | Non-sensitive config values |
| OAuth tokens | Hierarchical config by environment |
| Compliance: must rotate | Cost-sensitive (free tier) |

**Trick question**: If exam says "automatically rotate", answer is **Secrets Manager**. Parameter Store has no built-in rotation.

---

## Exam Tips

1. **Secrets Manager = rotation + cost**. Parameter Store = free + no rotation.
2. **SecureString in Parameter Store uses KMS** — Lambda needs `kms:Decrypt` permission.
3. **Secrets Manager versions**: AWSCURRENT, AWSPREVIOUS, AWSPENDING. During rotation, app may briefly use AWSPREVIOUS.
4. **Cache secrets** in Lambda — don't call Secrets Manager per invocation (latency + cost).
5. **Cross-account**: Both support cross-account via resource policies.

---

## Common Exam Scenarios

**Q: DB password needs to rotate every 30 days automatically?**
→ **Secrets Manager** with automatic rotation.

**Q: Store application configuration (not sensitive) for multiple environments?**
→ **Parameter Store** with hierarchy `/app/{env}/config`.

**Q: Lambda reads RDS password from Secrets Manager but gets AccessDenied?**
→ Lambda execution role needs `secretsmanager:GetSecretValue` AND if using CMK, `kms:Decrypt`.
