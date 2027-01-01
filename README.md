# Kubernetes End-to-End Project on Amazon EKS

## Project Overview

This project demonstrates the deployment of a containerized 2048 Game application on **Amazon Elastic Kubernetes Service (Amazon EKS)** using Kubernetes.

The objective is to understand Kubernetes deployment, service configuration, and application exposure on AWS cloud infrastructure.

## Project Architecture

The application is deployed using the following components:

- Amazon Web Services (AWS)
- Amazon Elastic Kubernetes Service (EKS)
- Kubernetes Pods
- Kubernetes Services
- kubectl
- eksctl

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS | Cloud Infrastructure |
| Amazon EKS | Managed Kubernetes |
| Kubernetes | Container Orchestration |
| kubectl | Kubernetes Cluster Management |
| eksctl | EKS Cluster Management |
| YAML | Kubernetes Configuration |

## Project Files

```text
kubernetes-end-to-end-project-on-eks/
│
├── 2048-pod.yaml
├── mygame-svc.yaml
├── README.md
│
├── image.png
├── image-1.png
├── image-2.png
├── image-3.png
└── image-4.png
```

## Implementation Steps

1. Configure AWS CLI and AWS credentials.
2. Create an Amazon EKS cluster.
3. Configure kubectl to connect to the EKS cluster.
4. Deploy the 2048 Game application using Kubernetes Pod configuration.
5. Expose the application using a Kubernetes Service.
6. Verify the deployment and access the application.

## Kubernetes Configuration

**Deployment / Pod configuration**

File: `2048-pod.yaml`

**Service configuration**

File: `mygame-svc.yaml`

## Screenshots

### Project Setup
![Project Setup](image.png)

### Kubernetes Deployment
![Kubernetes Deployment](image-1.png)

### Application Configuration
![Application Configuration](image-2.png)

### Kubernetes Service
![Kubernetes Service](image-3.png)

### Project Output
![Project Output](image-4.png)

## Learning Outcomes

- Understanding Amazon EKS architecture.
- Working with Kubernetes YAML manifests.
- Deploying applications on Kubernetes.
- Configuring Kubernetes Services.
- Managing Kubernetes resources using kubectl.
- Understanding AWS cloud infrastructure.

## Author

**Prashant Wagh**

- GitHub: [wagh22295-bot](https://github.com/wagh22295-bot)
- Project Repository: [Kubernetes End-to-End Project on EKS](https://github.com/wagh22295-bot/kubernetes-end-to-end-project-on-eks)

## Source Reference

This project is adapted from the original learning project:
[NotHarshhaa/DevOps-Projects](https://github.com/NotHarshhaa/DevOps-Projects)

---

**Project:** Kubernetes End-to-End Project on Amazon EKS  
**Domain:** AWS Cloud & DevOps
