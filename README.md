# CloudLaunch – Semester 3, Month 1 Assessment

This project demonstrates deploying a **static website** and designing a **secure VPC network layout** on AWS using core services like **S3, IAM, and VPC**. It also includes a bonus CloudFront integration for global, secure delivery.

---

## 📌 Task 1: Static Website Hosting + IAM Access Controls

### Buckets Created
- **cloudlaunch-site-bucket**  
  - Hosts a simple static website (HTML/CSS/JS).  
  - Publicly readable via CloudFront (OAC used for security).  

- **cloudlaunch-private-bucket**  
  - Stores private internal files.  
  - Only an IAM user (`cloudlaunch-user`) can upload (PutObject) and download (GetObject).  
  - **No public access**.  

- **cloudlaunch-visible-only-bucket**  
  - Visible by name but no content can be accessed.  
  - Helps demonstrate fine-grained permissions.  

### IAM User: `cloudlaunch-user`
- Limited access to the 3 buckets only.  
- Permissions:  
  - `ListBucket` on all three.  
  - `GetObject` on **site bucket**.  
  - `GetObject` + `PutObject` on **private bucket**.  
  - **No DeleteObject permissions anywhere**.  
  - No access to contents of **visible-only bucket**.  

**Custom IAM Policy** is included in this repo under [`policies/cloudlaunch-user-policy.json`](./policies/cloudlaunch-user-policy.json).

---

## 📌 Task 2: VPC Design – CloudLaunch Environment

### VPC
- **Name:** `cloudlaunch-vpc`  
- **CIDR:** `10.0.0.0/16`  

### Subnets
- **Public Subnet:** `10.0.1.0/24` – For future load balancers or public apps.  
- **Application Subnet:** `10.0.2.0/24` – For private app servers.  
- **Database Subnet:** `10.0.3.0/28` – For RDS-like services, private only.  

### Internet Gateway
- **cloudlaunch-igw** attached to VPC.  

### Route Tables
- **cloudlaunch-public-rt** → Associated with Public Subnet, routes `0.0.0.0/0` to IGW.  
- **cloudlaunch-app-rt** → Associated with Application Subnet (with no internet access).  
- **cloudlaunch-db-rt** → Associated with DB Subnet (with no internet access).  

### Security Groups
- **cloudlaunch-app-sg** → Allows HTTP (80) inside the VPC.  
- **cloudlaunch-db-sg** → Allows MySQL (3306) only from the App Subnet.  

---

## ⭐ Bonus: CloudFront with OAC
- Configured CloudFront distribution in front of the **site bucket**.  
- Used **Origin Access Control (OAC)** to block direct S3 public access.  
- All traffic now flows securely through CloudFront over HTTPS.  
- Faster, safer, and globally accessible.  

---

## 🔗 Links
- **Static Website (via CloudFront):** [dkstmxeym9lwg.cloudfront.net](dkstmxeym9lwg.cloudfront.net)  
- **S3 Website Endpoint (disabled for direct public access):** N/A (OAC already enabled)  

---

## 📖 Summary
- Built a **secure static website** hosted on S3 + CloudFront.  
- Implemented **strict IAM controls** for different levels of access.  
- Designed a **VPC network** with separate public, app, and DB subnets.  
- Ensured **best practices** with least-privilege IAM policies, private buckets, and locked-down subnets.  

---
