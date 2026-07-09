# TravelMemory - AWS Deployment using MERN Stack

## Project Overview

TravelMemory is a full-stack MERN (MongoDB, Express.js, React.js, Node.js) application deployed on Amazon Web Services (AWS). The project demonstrates deployment of a production-style web application using EC2, Nginx, PM2, MongoDB Atlas, and an AWS Application Load Balancer (ALB).

The deployment was designed to provide high availability by running the application on multiple EC2 instances behind an Application Load Balancer.

---

# Architecture

![Architecture](docs/architecture.png)

---

# Tech Stack

## Frontend
- React.js
- Bootstrap

## Backend
- Node.js
- Express.js

## Database
- MongoDB Atlas

## Web Server
- Nginx

## Process Manager
- PM2

## Cloud Platform
- Amazon Web Services (AWS)

---

# AWS Services Used

- Amazon EC2
- Application Load Balancer (ALB)
- Target Groups
- Security Groups
- Elastic IP
- MongoDB Atlas

---

# Project Architecture

```
                   Internet
                        │
                        ▼
          AWS Application Load Balancer
                    (HTTP : 80)
                        │
          ┌─────────────┴─────────────┐
          │                           │
          ▼                           ▼
      EC2 Instance 1             EC2 Instance 2
    Ubuntu + Nginx             Ubuntu + Nginx
          │                           │
      React + Node.js            React + Node.js
          │                           │
          └─────────────┬─────────────┘
                        │
                        ▼
                 MongoDB Atlas
```

---

# Features

- MERN Stack Application
- MongoDB Atlas Integration
- React Frontend Deployment
- Express REST API
- Nginx Reverse Proxy
- PM2 Process Management
- AWS Application Load Balancer
- Multiple EC2 Instance Deployment
- Load Balancing Verification
- Production-style Deployment Architecture

---

# Deployment Workflow

1. Launch Ubuntu EC2 instances.
2. Configure Security Groups.
3. Install Node.js and npm.
4. Clone the GitHub repository.
5. Configure MongoDB Atlas.
6. Deploy the backend application.
7. Deploy the React frontend.
8. Configure Nginx as a reverse proxy.
9. Manage backend services using PM2.
10. Create an Application Load Balancer.
11. Configure Target Groups and Health Checks.
12. Verify application accessibility and load balancing.

---

# Load Balancing Verification

The deployment was tested using two backend servers running on separate EC2 instances.

A custom `/hello` endpoint was temporarily used during testing to verify that requests were distributed between the two instances through the Application Load Balancer.

After verification, the testing changes were reverted to keep the application source code clean.

---

# Screenshots

Deployment screenshots are available in:

```
docs/screenshots/
```

The screenshots include:

- EC2 Instance Creation
- Security Group Configuration
- MongoDB Atlas Configuration
- Backend Deployment
- React Build
- Nginx Configuration
- PM2 Process Management
- Application Load Balancer
- Target Groups
- Health Checks
- Application Testing
- Load Balancing Verification

---

# Project Structure

```
TravelMemory
│
├── backend/
├── frontend/
├── docs/
│   ├── architecture.png
│   ├── deployment-report.md
│   └── screenshots/
└── README.md
```

---

# Testing

The deployment was validated using the following checks:

- Backend API testing using cURL
- React frontend accessibility
- MongoDB Atlas connectivity
- PM2 process monitoring
- Nginx reverse proxy validation
- ALB health checks
- Load balancing verification across two EC2 instances

---



# Learning Outcomes

This project provided hands-on experience with:

- Linux Administration
- Git & GitHub
- Node.js Deployment
- React Deployment
- MongoDB Atlas
- Nginx Reverse Proxy
- PM2
- AWS EC2
- Application Load Balancer
- Target Groups
- Health Checks
- High Availability Concepts
- Production Deployment Practices

---

# Author

**Vilas Ingle**

AWS | DevOps | MERN Stack | Linux

