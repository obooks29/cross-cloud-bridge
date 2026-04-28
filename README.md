# Cross-Cloud Audit Bridge (AWS to GCP)

This project demonstrates a production-grade serverless pipeline that bridges AWS and Google Cloud Platform. 

## 🏗️ Architecture
- **AWS API Gateway**: Ingests log events.
- **AWS Lambda (Python)**: Processes data and handles cross-cloud authentication.
- **AWS Secrets Manager**: Securely stores GCP Service Account credentials.
- **Google Cloud Storage (GCS)**: Final destination for audit logs.

## 🚀 Key Features
- **SDK-less Integration**: Uses REST API for GCS uploads to solve library dependency issues.
- **Secure Auth**: Implements OAuth 2.0 token exchange.
- **Identity Governance**: Adheres to the Principle of Least Privilege (PoLP).
