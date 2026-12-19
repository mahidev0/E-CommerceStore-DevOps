# E-Commerce Store – DevOps Deployment Project

## 1. Project Overview

This project focuses on containerizing and deploying a multi-service Node.js e-commerce application using Docker, Docker Compose, Terraform, and AWS EC2.

The objective is to build a reproducible, scalable, and secure deployment environment for a microservices-based application.

**Project Status:** In Progress

**Original Source Repository:** https://github.com/AtharvaAI/E-CommerceStore

## 2. Project Objectives

- Containerize individual application microservices.
- Configure Docker networking and persistent database storage.
- Perform local application and API testing.
- Publish Docker images to Docker Hub.
- Automate infrastructure provisioning using Terraform.
- Deploy the application on AWS EC2.
- Document implementation, testing, and deployment procedures.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend application |
| Node.js | Backend runtime |
| Express.js | REST API framework |
| MongoDB | Application database |
| Docker | Application containerization |
| Docker Compose | Multi-container orchestration |
| Terraform | Infrastructure as Code |
| AWS EC2 | Cloud deployment |
| AWS VPC | Cloud networking |
| Git and GitHub | Version control |
| Ubuntu / WSL | Local development environment |
| VS Code | Development and configuration |

## 4. Planned Application Architecture

The application consists of five application services and a MongoDB database.

| Service | Planned Port | Status |
|---|---:|---|
| Frontend | 80 | Pending |
| User Service | 3001 | Locally tested |
| Product Service | 3002 | Pending |
| Cart Service | 3003 | Pending |
| Order Service | 3004 | Pending |
| MongoDB | 27017 | Running locally |

The remaining application ports will be verified during implementation.

## 5. Implementation Status

### Phase 1: Development Environment Setup

- [x] Configure WSL Ubuntu 22.04.
- [x] Install and configure Docker.
- [x] Verify Docker installation.
- [x] Install Docker Compose.
- [x] Install Terraform.
- [x] Install AWS CLI.
- [x] Configure Git and VS Code.
- [x] Clone the original application repository.

### Phase 2: User Service Containerization

- [x] Analyze application source code.
- [x] Analyze application dependencies.
- [x] Create Dockerfile.
- [x] Create .dockerignore.
- [x] Build Docker image.
- [x] Verify Docker image.
- [x] Create custom Docker bridge network.
- [x] Deploy User Service container.
- [x] Verify application logs.
- [x] Test health endpoint.
- [x] Test user registration.
- [x] Test user login.
- [x] Verify database connectivity.

### Phase 3: MongoDB Integration

- [x] Pull MongoDB 7.0 image.
- [x] Create MongoDB container.
- [x] Configure persistent Docker volume.
- [x] Connect MongoDB to custom Docker network.
- [x] Verify MongoDB connectivity.
- [x] Verify registered user data.
- [ ] Configure database authentication for final deployment.

### Phase 4: Remaining Application Services

- [ ] Containerize Product Service.
- [ ] Containerize Cart Service.
- [ ] Containerize Order Service.
- [ ] Containerize Frontend.
- [ ] Perform individual service testing.
- [ ] Configure frontend-to-backend communication.

### Phase 5: Docker Compose Integration

- [ ] Create Docker Compose configuration.
- [ ] Configure service networking.
- [ ] Configure environment variables.
- [ ] Configure persistent storage.
- [ ] Perform end-to-end application testing.

### Phase 6: Docker Hub

- [ ] Create Docker Hub repositories.
- [ ] Tag application images.
- [ ] Push application images.
- [ ] Verify published images.

### Phase 7: Terraform Infrastructure

- [ ] Configure AWS authentication.
- [ ] Configure Terraform AWS provider.
- [ ] Create VPC.
- [ ] Create public subnet.
- [ ] Configure Internet Gateway.
- [ ] Configure route table.
- [ ] Configure security groups.
- [ ] Provision EC2 instance.
- [ ] Configure EC2 user-data.
- [ ] Configure Terraform outputs.
- [ ] Validate and apply Terraform configuration.

### Phase 8: AWS Deployment

- [ ] Install Docker automatically on EC2.
- [ ] Pull application images from Docker Hub.
- [ ] Deploy application containers.
- [ ] Verify public frontend accessibility