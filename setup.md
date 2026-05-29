# AWS Infrastructure — Negative Aura

## Architecture Overview

```
User Request
     │
     ▼
CloudFront CDN  ←── HTTPS Certificate (ACM)
     │
     ▼
S3 Bucket (Static Site Hosting)
     │
     ▼
IAM Policy (Restricted Public Read Access)
```

---

## Services Used

| Service | Purpose |
|---|---|
| S3 | Hosts all static website files |
| CloudFront | CDN — fast global delivery, HTTPS |
| ACM | Free SSL/TLS certificate for HTTPS |
| IAM | Secure access policies for the bucket |
| Route 53 | (Optional) Custom domain DNS management |

---

## S3 Bucket Setup

### 1. Create the bucket
```bash
aws s3 mb s3://negative-aura-site --region us-east-1
```

### 2. Enable static website hosting
```bash
aws s3 website s3://negative-aura-site \
  --index-document index.html \
  --error-document index.html
```

### 3. Set bucket policy (public read)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::negative-aura-site/*"
    }
  ]
}
```

### 4. Upload site files
```bash
aws s3 sync . s3://negative-aura-site \
  --exclude ".git/*" \
  --exclude "infrastructure/*" \
  --exclude "README.md"
```

---

## CloudFront Distribution Setup

### 1. Create distribution
- Origin domain: your S3 website endpoint
- Viewer protocol policy: Redirect HTTP to HTTPS
- Default root object: `index.html`
- Price class: Use only North America and Europe

### 2. Attach HTTPS certificate
- Request a free certificate via AWS Certificate Manager (ACM)
- Must be in **us-east-1** region for CloudFront
- Add your domain (e.g. negativeaura.com)
- Validate via DNS or email

### 3. Custom error pages
Set 403 and 404 errors to return `index.html` with status 200
so all page routes work correctly.

---

## IAM Security Setup

### Bucket policy principles applied
- Public read access granted only to `s3:GetObject`
- No public write, delete, or list permissions
- CloudFront origin access identity (OAI) used to restrict
  direct S3 access — users must go through CloudFront

### IAM user for deployments
```bash
# Create deploy user
aws iam create-user --user-name negative-aura-deploy

# Attach minimal S3 policy
aws iam put-user-policy \
  --user-name negative-aura-deploy \
  --policy-name S3DeployPolicy \
  --policy-document file://deploy-policy.json
```

### deploy-policy.json
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::negative-aura-site",
        "arn:aws:s3:::negative-aura-site/*"
      ]
    }
  ]
}
```

---

## Deployment Workflow

### Deploy updates
```bash
# Sync local files to S3
aws s3 sync . s3://negative-aura-site \
  --exclude ".git/*" \
  --exclude "infrastructure/*" \
  --delete

# Invalidate CloudFront cache so changes go live immediately
aws cloudfront create-invalidation \
  --distribution-id YOUR_DISTRIBUTION_ID \
  --paths "/*"
```

---

## Cost Estimate

| Service | Monthly Cost |
|---|---|
| S3 (static hosting) | ~$0.02 |
| CloudFront (first 1TB free) | $0 |
| ACM Certificate | Free |
| Route 53 (optional) | ~$0.50/month |
| **Total** | **~$0.52/month** |
