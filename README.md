# Furkan Demirci

**Backend and cloud engineer** · final-year Computer Engineering student at Akdeniz University · Antalya, Türkiye

I build backend systems, mostly with Java and Spring Boot, and run them in the cloud.

[![Portfolio](https://img.shields.io/badge/Portfolio-f4b43a?style=for-the-badge)](https://furkan-demirci.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0b4f5c?style=for-the-badge)](https://www.linkedin.com/in/furkandemirci0907/)
[![Email](https://img.shields.io/badge/Email-0b4f5c?style=for-the-badge)](mailto:furkandemirci888@gmail.com)
[![LeetCode](https://img.shields.io/badge/LeetCode-0b4f5c?style=for-the-badge)](https://leetcode.com/u/Furkan0709/)

> **Open to work:** backend (Spring Boot, FastAPI), cloud, DevOps and MLOps roles.
> Part-time remote, or on-site in Antalya.

## Vendora

**A complete e-commerce product where many stores sell in one place.** It started as a two-person course project; I now develop every part of it on my own.

[All repositories](https://github.com/Vendora-live) · [vendora.live](https://vendora.live)

| Part | What it does | Built with |
|---|---|---|
| [Backend](https://github.com/Vendora-live/vendora-backend) | One API for every client: stores, orders, refunds, coupons, shipping, Stripe and iyzico payments. 600+ automated tests | Java 21, Spring Boot, PostgreSQL, Redis |
| [Web](https://github.com/Vendora-live/vendora-frontend) | Separate areas for buyers, sellers and admins, with sales charts, in English and Turkish | Angular, TypeScript |
| [Mobile](https://github.com/Vendora-live/vendora-mobile) | One Android and iOS app for buyers and sellers, with push notifications. 800+ automated tests | Flutter, Riverpod |
| [AI assistant](https://github.com/Vendora-live/vendora-ai) | Turns a question about sales or orders into an SQL query, explains the result and draws a chart | Python, FastAPI, LangGraph |
| [Cloud](https://github.com/Vendora-live/vendora-infra) | Production on AWS and a separate staging environment on Azure, both written as code | Terraform, AWS, Azure |

```mermaid
flowchart LR
    W[Web app<br/>Angular on S3, CloudFront] --> S
    M[Mobile app<br/>Flutter] --> S
    S[Backend on AWS EC2<br/>Nginx, Spring Boot, Redis]
    S --> P[(PostgreSQL<br/>Amazon RDS)]
    S --> A[AI assistant<br/>Python, own server]
    S --> Y[Payments<br/>Stripe, iyzico]
```

Two decisions I would point to:

- **Modules instead of microservices.** Spring Modulith keeps the parts separate, and a test fails if one module reaches into another.
- **Events that are not lost.** An "order paid" event is saved in the same database transaction as the payment (transactional outbox), so a failed email is sent again later.

## Other projects

| Project | What it is | Built with |
|---|---|---|
| [ApplyTrack](https://github.com/Furkan0907/internship-and-job-application-tracker) | Serverless job application tracker that runs on two clouds ([demo video](https://youtu.be/EngsrgSrRRc)) | Python, Azure Functions, AWS Lambda, Terraform |
| BIST 100 analysis agent (private) | Answers questions about 30 stocks with a language model I fine-tuned and run locally | Python, QLoRA, Ollama |
| Virtual try-on (team capstone, in progress) | Will show clothes on you before you buy. I'm responsible for MLOps: cloud training environment, checkpoints and CI/CD | Not decided yet |
| [Sandwich Shield](https://github.com/Furkan0907/monad-blitz-hackathon) | Token exchange that makes sandwich attacks unprofitable, built alone at a hackathon ([live demo](https://monad-blitz-hackathon-jet.vercel.app)) | Solidity |

## Tools I use

| | |
|---|---|
| **Backend** | ![Java](https://img.shields.io/badge/Java-0b4f5c?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-0b4f5c?style=flat-square&logo=springboot&logoColor=white) ![Python](https://img.shields.io/badge/Python-0b4f5c?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-0b4f5c?style=flat-square&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0b4f5c?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-0b4f5c?style=flat-square&logo=redis&logoColor=white) |
| **Web and mobile** | ![Angular](https://img.shields.io/badge/Angular-0b4f5c?style=flat-square&logo=angular&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-0b4f5c?style=flat-square&logo=typescript&logoColor=white) ![Flutter](https://img.shields.io/badge/Flutter-0b4f5c?style=flat-square&logo=flutter&logoColor=white) |
| **Cloud and DevOps** | ![AWS](https://img.shields.io/badge/AWS-0b4f5c?style=flat-square) ![Azure](https://img.shields.io/badge/Azure-0b4f5c?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-0b4f5c?style=flat-square&logo=terraform&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-0b4f5c?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0b4f5c?style=flat-square&logo=githubactions&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-0b4f5c?style=flat-square&logo=linux&logoColor=white) |
| **Machine learning** | ![QLoRA](https://img.shields.io/badge/QLoRA-0b4f5c?style=flat-square) ![Ollama](https://img.shields.io/badge/Ollama-0b4f5c?style=flat-square&logo=ollama&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-0b4f5c?style=flat-square&logo=langgraph&logoColor=white) |
