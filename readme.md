CI/CD + Docker + Kubernetes Deployment with Monitoring
Week 4 Capstone Case Study – Full DevOps Pipeline
📌 Project Overview

This project demonstrates a complete end-to-end DevOps pipeline using modern tools and AWS cloud services. The application is containerized using Docker, automatically built and pushed to AWS ECR using GitHub Actions, deployed to Kubernetes, and monitored using Prometheus and Grafana.

The main objective of this project is to implement CI/CD automation, container orchestration, monitoring, and cost control using AWS Free Tier services.

🎯 Project Objectives

• Containerize application using Docker
• Automate build and deployment using GitHub Actions (CI/CD)
• Push Docker image to AWS Elastic Container Registry (ECR)
• Deploy application on Kubernetes cluster
• Monitor application health using Prometheus and Grafana
• Apply AWS Free Tier cost control and cleanup

🏗 Architecture Flow

Developer pushes code to GitHub
↓
GitHub Actions CI/CD Pipeline triggers
↓
Docker image is built automatically
↓
Docker image is pushed to AWS ECR
↓
Kubernetes pulls image from ECR
↓
Application runs inside Kubernetes Pods
↓
Prometheus collects metrics
↓
Grafana displays monitoring dashboard

🧰 Tools and Technologies Used

GitHub – Source code management
GitHub Actions – CI/CD automation
Docker – Containerization
AWS ECR – Docker image storage
Kubernetes (Minikube / EKS) – Container orchestration
kubectl – Kubernetes command tool
Prometheus – Monitoring tool
Grafana – Visualization dashboard
AWS Free Tier – Cost optimization

🐳 Docker Implementation

Dockerfile was created to containerize the application.

Docker image build command:

docker build -t case-study-app .

Docker container run command:

docker run -p 5000:5000 case-study-app

This ensures the application runs inside a container.

🚀 CI/CD Pipeline using GitHub Actions

The CI/CD pipeline automatically runs when code is pushed to GitHub.

Pipeline Steps:

Checkout source code from GitHub

Configure AWS credentials securely

Login to AWS ECR

Build Docker image

Push Docker image to ECR

Deploy application to Kubernetes

Workflow file location:

.github/workflows/deploy.yml

📦 AWS ECR (Elastic Container Registry)

AWS ECR is used to store Docker images securely.

Example image format:

<aws_account_id>.dkr.ecr.<region>.amazonaws.com/case-study-app

Kubernetes pulls image from ECR during deployment.

☸ Kubernetes Deployment

Kubernetes is used to deploy and manage containers.

Files used:

deployment.yaml
service.yaml

Deployment commands:

kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

Check pods:

kubectl get pods

Check services:

kubectl get services

📊 Monitoring using Prometheus and Grafana

Prometheus collects metrics such as:

• CPU usage
• Memory usage
• Pod health
• Container performance

Grafana displays monitoring dashboards and helps visualize application performance.

This helps in real-time monitoring and troubleshooting.

🔄 Complete Pipeline Flow

GitHub → GitHub Actions → Docker → AWS ECR → Kubernetes → Prometheus → Grafana

This creates a fully automated DevOps pipeline.

💰 AWS Free Tier Usage and Cost Control

AWS Free Tier was used to avoid charges.

Cost optimization steps taken:

• Used free tier eligible EC2 instances
• Deleted ECR repositories after testing
• Deleted Kubernetes cluster after completion
• Terminated EC2 instances
• Removed load balancers
• Monitored AWS billing dashboard

🧹 Resource Cleanup

After successful deployment and testing, all AWS resources were deleted to prevent unnecessary charges.

Deleted resources include:

• EC2 instances
• Kubernetes cluster
• ECR repositories
• Load balancers

This is an important DevOps best practice for cost control.

📁 Project Structure

case_study/

app.py / app.js
Dockerfile
deployment.yaml
service.yaml
.github/workflows/deploy.yml
README.md

✅ Final Outcome

• Application successfully containerized using Docker
• Fully automated CI/CD pipeline created
• Docker image stored in AWS ECR
• Application deployed on Kubernetes cluster
• Monitoring implemented using Prometheus and Grafana
• AWS resources cleaned up to prevent cost

🎓 Learning Outcome

This project helped gain practical experience in:

• Docker containerization
• CI/CD pipeline automation
• Kubernetes deployment
• AWS ECR integration
• Monitoring using Prometheus and Grafana
• AWS cost optimization
