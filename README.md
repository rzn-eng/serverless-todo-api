Serverless To-Do API (AWS)

Overview

This project implements a serverless REST API using AWS services to manage a simple to-do list. The API supports basic CRUD operations without managing servers.

Architecture

- Amazon API Gateway exposes REST endpoints.
- AWS Lambda processes API requests.
- Amazon DynamoDB stores tasks.
- Amazon S3 hosts the frontend.
- Amazon CloudWatch logs system activity.
- AWS IAM manages permissions.

Architecture Diagram

"Architecture" (architecture-diagram.png)

API Endpoints

Method| Endpoint
POST| /create
GET| /tasks

Deployment (Minimal)

1. Create DynamoDB table "Todos" with primary key "id"
2. Create one Lambda function
3. Connect it to API Gateway
4. Upload frontend to S3

Learning Outcomes

- Serverless architecture basics
- API Gateway + Lambda integration
- DynamoDB usage
- IAM and CloudWatch basics

Author

Your Name
