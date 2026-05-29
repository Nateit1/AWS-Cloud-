# 👕 Negative Aura — AWS Cloud Deployment

> A lifestyle clothing brand website deployed on AWS with S3 static hosting, CloudFront CDN, HTTPS via ACM, and IAM security policies.

![AWS](https://img.shields.io/badge/AWS-S3%20%7C%20CloudFront%20%7C%20ACM%20%7C%20IAM-orange?style=flat-square&logo=amazon-aws)
![HTML/CSS](https://img.shields.io/badge/HTML%2FCSS-Frontend-blue?style=flat-square)
![HTTPS](https://img.shields.io/badge/HTTPS-Secured-green?style=flat-square)

---

## 📌 What It Does

Negative Aura is a lifestyle clothing brand I founded. This repo documents the full AWS cloud deployment of the brand website — covering static site hosting, global CDN delivery, HTTPS security, and IAM access control.

---

## 📸 Screenshots

### Home
<img width="2767" height="1594" alt="download" src="https://github.com/user-attachments/assets/ff2e435a-4d20-4d07-829b-ec412a75c939" />

### Products
<img width="1382" height="783" alt="Untitled 1" src="https://github.com/user-attachments/assets/181ba551-1c0e-4a4d-bbf8-f41fa8106ea4" />

### Prices
<img width="1381" height="727" alt="Untitled 52" src="https://github.com/user-attachments/assets/810a9b04-52bd-47c2-9cad-fdf3292b359b" />

### About Us
<img width="1377" height="814" alt="Untitled 6" src="https://github.com/user-attachments/assets/3a7fbdfb-97f4-493a-aa0c-bed3becb16cf" />

### Sales
<img width="1378" height="592" alt="Untitled 50" src="https://github.com/user-attachments/assets/c5b95b5b-17dc-4150-bee4-40d43c79d084" />


### Contacts

<img width="1381" height="714" alt="Untitled 5" src="https://github.com/user-attachments/assets/8fb56cc4-2961-444d-8150-0be873ccdfa8" />





---

## ☁️ AWS Architecture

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

## 🛠️ Services Used

| Service | Purpose |
|---|---|
| **S3** | Hosts all static website files |
| **CloudFront** | CDN for fast global delivery + HTTPS |
| **ACM** | Free SSL/TLS certificate |
| **IAM** | Secure bucket access policies |

---

## 🚀 Features

- Static site hosted on AWS S3
- CloudFront CDN for fast global content delivery
- HTTPS enforced via AWS Certificate Manager (ACM)
- IAM bucket policy restricts access to read-only
- Separate IAM deploy user with minimal permissions
- CloudFront cache invalidation on every deployment
- Multi-page site: Home, Products, Prices, About, Contacts, Sales

---

## 📄 Pages

| Page | Description |
|---|---|
| index.html | Home — hero section with shop now CTA |
| page1.html | Products — full product grid with Order Now buttons |
| page2.html | Contacts — phone, email, and Google Maps embed |
| page3.html | About Us — founder and team profiles |
| page4.html | Prices — T-shirts $5, Hoodies $10, Long Sleeves $15 |
| page5.html | Sales — Buy 1 Get 1 Free form |

---

## 🏃 How to Deploy

```bash
# Install AWS CLI
pip install awscli

# Configure credentials
aws configure

# Sync files to S3
aws s3 sync . s3://negative-aura-site \
  --exclude ".git/*" \
  --exclude "infrastructure/*" \
  --exclude "README.md"

# Invalidate CloudFront cache
aws cloudfront create-invalidation \
  --distribution-id YOUR_DISTRIBUTION_ID \
  --paths "/*"
```

Full infrastructure setup documented in [`infrastructure/setup.md`](infrastructure/setup.md)

---

## 💰 Monthly Cost

| Service | Cost |
|---|---|
| S3 | ~$0.02 |
| CloudFront | $0 (free tier) |
| ACM Certificate | Free |
| **Total** | **~$0.02/month** |

---

## 🔗 Links

- 🌐 [Live Site](http://itss3300504f24ntsegai.s3-website-us-east-1.amazonaws.com)
- 📸 [Instagram](https://www.instagram.com/nega.tiveaura)
- 💼 [Portfolio](https://af19o4udzm.mobirisesite.com/)
