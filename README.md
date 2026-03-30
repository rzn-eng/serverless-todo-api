Serverless To-Do API (AWS)

Overview

This project demonstrates a serverless REST API built using AWS services to manage a simple to-do list. The API allows users to perform basic CRUD operations without managing servers.

Architecture

- Amazon API Gateway exposes REST endpoints
- AWS Lambda handles backend logic
- Amazon DynamoDB stores data
- Amazon S3 hosts the frontend
- Amazon CloudWatch logs activity
- AWS IAM manages permissions

Architecture Diagram

"Architecture" (architecture-diagram.png)

API Endpoints

Method| Endpoint
GET| /tasks

Deployment Steps

1. Create DynamoDB table "Todos" with primary key "id"
2. Create Lambda function and upload code
3. Connect Lambda to API Gateway
4. Deploy API
5. Upload frontend to S3 (optional)

Learning Outcomes

- Serverless architecture design
- API Gateway and Lambda integration
- DynamoDB usage
- IAM roles and permissions
- CloudWatch monitoring
