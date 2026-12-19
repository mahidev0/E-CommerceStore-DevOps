# E-Commerce Store – DevOps Deployment Project

## 1. Project Overview

This project focuses on containerizing and deploying a multi-service Node.js e-commerce application using Docker, Docker Compose, Terraform, and AWS EC2.

The objective is to build a reproducible, maintainable, and secure deployment environment for a microservices-based application.

**Project Status:** In Progress – Backend Containerization and Basic Functional Testing Completed

**Last Updated:** 19 December 2026

**Original Source Repository:** https://github.com/AtharvaAI/E-CommerceStore

**DevOps Implementation Repository:** https://github.com/mahidev0/E-CommerceStore-DevOps

## 2. Project Objectives

- Containerize individual application microservices.
- Configure Docker networking and persistent database storage.
- Perform local application and API testing.
- Troubleshoot application and container issues.
- Configure inter-service communication.
- Publish Docker images to Docker Hub.
- Automate infrastructure provisioning using Terraform.
- Deploy the application on AWS EC2.
- Document implementation, testing, and deployment procedures.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend application |
| Node.js 22 | Backend runtime |
| Express.js | REST API framework |
| MongoDB 7.0 | Application database |
| Docker | Application containerization |
| Docker Compose | Multi-container orchestration |
| Nginx (Planned) | Frontend hosting and API reverse proxy |
| Terraform | Infrastructure as Code |
| AWS EC2 | Cloud deployment |
| AWS VPC | Cloud networking |
| Git and GitHub | Version control |
| Ubuntu 22.04 / WSL | Local development environment |
| VS Code | Development and configuration |

## 4. Application Architecture

The application consists of five application services and a shared MongoDB instance with separate logical databases.

| Service | Port | Image | Status |
|---|---:|---|---|
| Frontend | 80 (Planned) | Pending | Pending |
| User Service | 3001 | ecommerce-user-service:v1 | Tested |
| Product Service | 3002 | ecommerce-product-service:v1 | Tested |
| Cart Service | 3003 | ecommerce-cart-service:v1 | Tested |
| Order Service | 3004 | ecommerce-order-service:v2 | Tested |
| MongoDB | 27017 | mongo:7.0 | Running locally |

### Docker Networking

- Network name: ecommerce-network
- Network type: Bridge
- Internal communication: Docker container names and service ports
- Backend host port bindings: 127.0.0.1
- MongoDB host port exposure: None
- Persistent volume: ecommerce-mongo-data
- MongoDB data directory: /data/db

### Database Configuration

| Service | Database |
|---|---|
| User Service | ecommerce_users |
| Product Service | ecommerce_products |
| Cart Service | ecommerce_carts |
| Order Service | ecommerce_orders |

### Inter-Service Communication

- Cart Service communicates with Product Service.
- Order Service communicates with Cart Service and Product Service.
- All four backend services communicate with MongoDB.
- Frontend-to-backend communication will be configured during frontend containerization.

## 5. Implementation Status

### Phase 1: Development Environment Setup

- [x] Configure WSL Ubuntu 22.04.
