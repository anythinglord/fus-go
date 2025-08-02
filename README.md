# Secure File Manager (Local AWS Project)

This project simulates a secure file upload service using AWS services, all running locally via LocalStack. It uses Terraform to define cloud resources as code.

## 🧩 Technologies Used

- **LocalStack** – to simulate AWS services locally
- **Terraform** – to define AWS infrastructure
- **AWS CLI v2** – to interact with AWS resources
- **S3** – for storing uploaded files
- **DynamoDB** (coming soon) – for tracking file metadata
- **SQS + Lambda** (coming soon) – for background processing

---

## 🚀 Project Goals

1. Upload files through an API and store them in an S3 bucket.
2. Store metadata (e.g., file name, timestamp) in DynamoDB.
3. Use SQS + Lambda for asynchronous processing (e.g., file scanning, validation).

---

## ⚙️ Setup

### 1. Prerequisites

- Docker
- AWS CLI v2
- Terraform >= 1.0
- `yay` (for installing packages on Manjaro)

### 2. Install LocalStack

Using Docker Compose:

```bash
docker-compose up -d
```# repo
