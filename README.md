# AWS Serverless Auction Platform

A serverless microservices-based auction platform built with **Node.js** and the **Serverless Framework** on **AWS**.  
Each service is independently deployed and manages its own resources and logic.

---

## 🧩 Microservices

| Service | Repository |
|:--|:--|
| 🔐 **Auth Service** | [auth-service](https://github.com/IvanParkhomchuk/sls-auth-service) |
| 🪙 **Auction Service** | [auction-service](https://github.com/IvanParkhomchuk/sls-auction-service) |
| 🔔 **Notification Service** | [notification-service](https://github.com/IvanParkhomchuk/sls-notification-service) |

---

## ☁️ AWS Services Used

The platform is fully serverless and leverages the following AWS components:

- **AWS Lambda** — Executes backend logic without managing servers  
- **Amazon API Gateway** — Exposes RESTful endpoints for each microservice  
- **Amazon DynamoDB** — NoSQL database for storing auction and user data  
- **Amazon S3** — Stores auction images and media assets  
- **Amazon SES (Simple Email Service)** — Sends email notifications related to auctions and user activity  
- **Amazon SQS (Simple Queue Service)** — Processes messages and event-driven workflows  
- **Amazon CloudWatch** — Logs, metrics, and performance monitoring  
- **AWS IAM** — Secure permissions and inter-service communication  

---

## ⚙️ Tech Stack

- **Node.js**  
- **Serverless Framework**  
- **AWS SDK v3**  
- **Middy / Joi / UUID** — Middleware and validation utilities  

---

## 🚀 Deployment

Each service can be deployed independently using the Serverless Framework:

```bash
cd auction-service
npm install
serverless deploy
