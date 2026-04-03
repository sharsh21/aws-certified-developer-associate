# KMS — Key Management Service & Encryption

## What Is It?
KMS is AWS's **managed encryption key service**. It creates, stores, and controls cryptographic keys used to encrypt your data. You never see the raw key material — KMS handles key security, rotation, and audit.

**Real-World**: Your healthcare app stores patient records in DynamoDB. HIPAA requires encryption at rest. You use KMS to manage the encryption keys. Every encrypt/decrypt call is logged in CloudTrail — full audit trail of who accessed what data and when.

---

## KMS Key Types

### AWS Managed Keys
- Created and managed by AWS on your behalf
- Format: `aws/service-name` (e.g., `aws/s3`, `aws/dynamodb`, `aws/lambda`)
- **Free**, auto-rotated every year
- You can't control key policy directly

### Customer Managed Keys (CMK)
- You create and control
- Custom key policy (who can use/manage the key)
- Manual or automatic rotation (every year when enabled)
- **Cost**: ~$1/month per key + $0.03 per 10,000 API calls
- Use when: you need fine-grained access control or compliance requirements

### AWS Owned Keys
- AWS manages internally (e.g., for S3 SSE-S3)
- You don't see them at all — fully transparent

---

## Envelope Encryption — Critical Concept

**Problem**: KMS can only encrypt data up to **4KB**. Most real data is larger.

**Solution**: Envelope encryption.

```
Step 1: GenerateDataKey → returns:
  - Plaintext Data Key (DEK) — use to encrypt your data
  - Encrypted Data Key (encrypted by KMS CMK)

Step 2: Use plaintext DEK to encrypt your 1GB file
Step 3: Delete plaintext DEK from memory
Step 4: Store encrypted DEK alongside encrypted file

--- DECRYPT ---
Step 1: Call KMS Decrypt with encrypted DEK → get plaintext DEK
Step 2: Use plaintext DEK to decrypt your file
```

```
[Encrypted File] + [Encrypted DEK] → send to cloud storage
                                        ↓
                              To decrypt: KMS decrypts DEK,
                              DEK decrypts file. KMS never 
                              sees your actual data!
```

**Why it matters for exam**: AWS SDKs (S3, DynamoDB) do this automatically with SSE-KMS. You're tested on understanding the flow.

---

## KMS API Calls

| API | What it does | Size limit |
|-----|-------------|-----------|
| `Encrypt` | Encrypt plaintext with CMK | 4KB |
| `Decrypt` | Decrypt ciphertext | 4KB |
| `GenerateDataKey` | Create DEK (plaintext + encrypted) | N/A |
| `GenerateDataKeyWithoutPlaintext` | Create encrypted DEK only (for future use) | N/A |
| `ReEncrypt` | Re-encrypt without exposing plaintext | N/A |
| `DescribeKey` | Get key metadata | N/A |
| `CreateKey` | Create new CMK | N/A |

---

## KMS Key Policy

Every KMS key has a key policy (resource-based policy):

```json
{
  "Statement": [
    {
      "Sid": "Enable IAM policies",
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::123456789:root"},
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "Allow Lambda to use key",
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::123456789:role/lambda-role"},
      "Action": ["kms:Decrypt", "kms:GenerateDataKey"],
      "Resource": "*"
    },
    {
      "Sid": "Allow key administrators",
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::123456789:user/admin"},
      "Action": [
        "kms:Create*", "kms:Describe*", "kms:Enable*",
        "kms:List*", "kms:Put*", "kms:Update*",
        "kms:Revoke*", "kms:Disable*", "kms:Delete*"
      ],
      "Resource": "*"
    }
  ]
}
```

**Key Insight**: Without `"AWS": "arn:aws:iam::ACCOUNT:root"` in key policy, IAM policies CANNOT grant KMS access. The root account entry is what enables IAM delegation.

---

## KMS Key Rotation

**Automatic rotation** (Customer Managed Keys):
- Rotates every **365 days** automatically
- Old key material retained to decrypt old data
- New key material created for new encryptions
- Same Key ID — applications don't change

**Manual rotation**: Create new key, update applications to use new ARN, schedule old key deletion.

**AWS Managed Keys**: Automatically rotated every 3 years (you can't control).

---

## KMS Multi-Region Keys

Replicate KMS keys to multiple regions:

```
Primary key: us-east-1 → arn:aws:kms:us-east-1:123:key/abc123
Replica key: eu-west-1 → arn:aws:kms:eu-west-1:123:key/abc123
```

Same key material in both regions. Can encrypt in one region, decrypt in another without re-encrypting.

**Use Case**: 
- DynamoDB Global Tables with client-side encryption
- Aurora Global Database encryption
- Disaster recovery: data encrypted in us-east-1 can be decrypted in eu-west-1 failover

---

## Encryption in AWS Services

### S3 Encryption

| Mode | Who holds key | Audit trail | Use when |
|------|-------------|-------------|---------|
| SSE-S3 | AWS | No | Basic encryption, no audit needed |
| SSE-KMS | KMS (CMK or AWS managed) | Yes (CloudTrail) | Compliance, audit required |
| SSE-C | You (per request) | No | You must hold the key |
| Client-side | You | No | Maximum control |

**Force SSE-KMS via bucket policy**:
```json
{
  "Effect": "Deny",
  "Action": "s3:PutObject",
  "Condition": {
    "StringNotEquals": {
      "s3:x-amz-server-side-encryption": "aws:kms"
    }
  }
}
```

### EBS Encryption
- Encrypts volume data, snapshots, transferred data
- Uses CMK (default: `aws/ebs`)
- Snapshots of encrypted volumes are encrypted
- Snapshots copied to another region: re-encrypted with destination region's key

### RDS Encryption
- Must be enabled at DB creation time
- Encrypts storage, automated backups, read replicas, snapshots
- Read replicas in different region → uses destination region's KMS key

### Lambda Encryption
- Environment variables: encrypted with Lambda managed key by default
- Use CMK for audit trail: `kms:Decrypt` needed in Lambda execution role

---

## Secrets Manager

Not just a secret store — **rotation + integration**:

```
Lambda reads DB password:
  App → Secrets Manager → (decrypts with KMS) → returns password

Rotation:
  Scheduled Lambda → generates new password → updates DB → updates Secrets Manager
  App reads new password transparently
```

### Secrets Manager vs Parameter Store

| Feature | Secrets Manager | Parameter Store |
|---------|----------------|----------------|
| Secret rotation | Yes (built-in) | No (manual Lambda) |
| Cost | ~$0.40/secret/month | Free (standard), small fee for advanced |
| Size | 64KB | 4KB (standard), 8KB (advanced) |
| Cross-account | Yes | Yes |
| KMS integration | Yes (mandatory) | Optional |
| Use when | DB passwords, API keys needing rotation | Config values, feature flags |

### Parameter Store Types

| Type | Encryption | Size | Cost |
|------|-----------|------|------|
| String | No | 4KB | Free |
| StringList | No | 4KB | Free |
| SecureString | Yes (KMS) | 4KB | Free (standard) |

**Parameter Store Hierarchy**:
```
/app/prod/database/password
/app/prod/database/host
/app/staging/database/password
```

Retrieve entire path: `GetParametersByPath("/app/prod/")`

---

## Good Practices

| Practice | Reason |
|----------|--------|
| Use CMK for sensitive data | Audit trail, key control, compliance |
| Enable key rotation | Limit key compromise window |
| Separate keys per service/environment | Blast radius control |
| Use Secrets Manager for DB credentials | Auto-rotation, no manual update |
| Use Parameter Store for config (non-secrets) | Free, hierarchical, integration with SSM |
| Log KMS usage via CloudTrail | Detect unusual access patterns |
| Use key policy + IAM (defense in depth) | Key policy grants access, IAM refines |

---

## Bad Practices

| Anti-Pattern | Impact | Fix |
|-------------|--------|-----|
| Hardcoding secrets in Lambda env vars | Secrets visible in console | Use Secrets Manager / Parameter Store SecureString |
| One KMS key for everything | Compromised key = all data at risk | Separate keys per service/sensitivity level |
| Not enabling CloudTrail for KMS | Can't audit who decrypted what | Enable CloudTrail data events for KMS |
| Deleting KMS key before migrating data | Permanent data loss | Schedule deletion (7-30 day window), decrypt first |
| Using SSE-S3 when compliance requires key control | No audit trail | Use SSE-KMS with CMK |

---

## Exam Tips

1. **KMS encrypts up to 4KB directly**. For larger data → **envelope encryption** (GenerateDataKey).
2. **CloudTrail logs every KMS API call** — who encrypted/decrypted, when, from where.
3. **Key deletion has a waiting period**: 7-30 days (can cancel during this period).
4. **Cross-region**: Keys are regional. Copying encrypted EBS snapshot to another region uses the OTHER region's key.
5. **Secrets Manager rotation** uses a Lambda function under the hood.
6. **Parameter Store SecureString**: stored encrypted with KMS, but no auto-rotation.
7. **IAM alone cannot grant KMS access** unless the key policy first allows the root account.
8. **`kms:ViaService` condition**: restrict key usage to specific AWS services only.

---

## Common Exam Scenarios

**Q: Lambda reads encrypted SSM Parameter. Getting AccessDenied?**
→ Lambda execution role needs `kms:Decrypt` on the KMS key used for the SecureString.

**Q: Rotate DB password automatically?**
→ Use **Secrets Manager** with rotation enabled.

**Q: Encrypt data larger than 4KB with KMS?**
→ Use `GenerateDataKey` → **envelope encryption**.

**Q: Audit who accessed which secret?**
→ Use **Secrets Manager** (KMS keys) + **CloudTrail** (logs every decrypt call).

**Q: Copy encrypted EBS snapshot from us-east-1 to eu-west-1?**
→ Snapshot is re-encrypted with a **KMS key in eu-west-1** — you need a key there.
