# TechPathway Challenge 2 — Full-Stack Deployment with Jenkins, Docker, and AWS

![AWS](https://img.shields.io/badge/Cloud-AWS-orange)
![Terraform](https://img.shields.io/badge/IaC-Terraform-844FBA)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED)
![Jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins-D24939)
![Amazon ECS](https://img.shields.io/badge/Runtime-ECS_Fargate-FF9900)

## Project Overview

This project deploys a full-stack TechPathway application to AWS. The frontend is a React application served by Nginx, and the backend is a Node.js/Express API. Each component is packaged into a Docker image, stored in Amazon Elastic Container Registry (ECR), and run as a separate Amazon ECS Fargate service.

An Application Load Balancer (ALB) provides the public application endpoint and routes requests based on path. Jenkins, hosted on an EC2 instance, automates testing, image builds, ECR publishing, and ECS service updates.

Terraform provisions the AWS infrastructure.

## Objectives

- Deploy a full-stack application with distinct frontend and backend services.
- Containerize the React/Nginx frontend and Express backend.
- Provision AWS infrastructure using Terraform.
- Build an automated Jenkins CI/CD pipeline.
- Store frontend and backend images in Amazon ECR.
- Deploy both applications to ECS Fargate.
- Route browser and API traffic through an ALB.
- Verify application availability, pipeline success, and target health.

## Solution Architecture

```mermaid
flowchart LR
    Dev[Developer] --> GH[GitHub Repository]
    GH -->|SCM polling| J[Jenkins on EC2]
    J -->|Tests and Docker builds| ECR[Amazon ECR]
    ECR --> ECSF[ECS Fargate Frontend<br/>React + Nginx]
    ECR --> ECSB[ECS Fargate Backend<br/>Node.js + Express]
    User[Browser] -->|HTTP :80| ALB[Application Load Balancer]
    ALB -->|Other paths| ECSF
    ALB -->|/api/*| ECSB
    TF[Terraform] -. provisions .-> J
    TF -. provisions .-> ALB
    TF -. provisions .-> ECSF
    TF -. provisions .-> ECSB
    TF -. provisions .-> ECR
```

### Request flow

- Browser requests that do not match `/api/*` are routed to the frontend target group.
- Requests under `/api/*` are routed to the backend target group.
- The frontend is served by Nginx on port `80`.
- The Express backend listens on port `8080`.

### Deployment flow

1. Jenkins checks the GitHub repository for source changes.
2. The pipeline checks out the repository.
3. Backend and frontend tests are run.
4. Docker images are built for both components.
5. Jenkins authenticates to ECR using the EC2 instance profile.
6. Images are pushed to the separate ECR repositories.
7. Jenkins updates the backend and frontend ECS services.
8. The ALB target groups and application endpoint are checked.

## Technology Stack

| Technology | Purpose |
|---|---|
| React | Frontend application |
| Nginx | Frontend web server |
| Node.js / Express | Backend API |
| Docker | Container packaging for both services |
| Amazon ECR | Container image registry |
| Amazon ECS / AWS Fargate | Managed frontend and backend runtime |
| Application Load Balancer | Public entry point and path-based routing |
| Jenkins | CI/CD automation |
| Amazon EC2 | Jenkins host |
| Terraform | Infrastructure as Code |
| AWS IAM instance profile | Jenkins AWS access |
| Amazon VPC | Networking, subnets, routing, and security groups |

## AWS Infrastructure

Terraform defines the infrastructure in the `infrastructure/` directory, including:

- VPC, public subnets, internet gateway, and route table
- Security groups for Jenkins, ALB, and ECS tasks
- Jenkins EC2 instance and instance profile
- Frontend and backend ECR repositories
- ECS cluster, task definitions, and services
- Application Load Balancer, target groups, listener, and routing rule
- IAM roles and outputs

**Region:** `us-east-1` (US East – N. Virginia)

This cost-conscious demonstration uses public subnets and public IP assignment for Fargate tasks rather than private subnets behind a NAT Gateway. This is not the recommended production network posture.

## Jenkins Pipeline

The root-level `Jenkinsfile` defines the pipeline. The successful SCM-triggered Build #4 included stages for:

- SCM checkout
- Backend tests
- Frontend tests
- Docker image builds
- ECR login and image pushes
- Backend ECS deployment
- Frontend ECS deployment
- Cleanup and deployment confirmation

Jenkins uses an EC2 instance profile for AWS permissions instead of embedding long-lived AWS access keys in the pipeline.

## Verification Results

The project report recorded these successful checks:

- Public TechPathway frontend returned a `SUCCESS` status and generated GUID.
- ECS cluster was active.
- Frontend and backend services each had one running task.
- Both ALB target groups had one healthy target.
- Jenkins Build #4 was triggered by an SCM change and completed successfully.
- Both frontend and backend deployments completed.

### Endpoints recorded during validation

| Resource | Recorded address |
|---|---|
| Application | `http://techpathway-ch2-alb-1013528153.us-east-1.elb.amazonaws.com` |
| Jenkins dashboard | Private demonstration endpoint (not published) |
| Jenkins job | `TechPathway-Challenge-2` |

These addresses are the endpoints recorded in the project submission evidence; their current availability may change. The Jenkins demonstration instance was documented as lacking application-level authentication at the time of evidence capture. It should not be considered a production-secure configuration.

## Repository Structure

```text
techpathway-tech-challenge-2/
├── backend/                  # Express API, tests, and Dockerfile
├── frontend/                 # React app, Nginx config, and Dockerfile
├── infrastructure/           # Terraform AWS resources
├── Jenkinsfile               # CI/CD pipeline
└── README.md                 # Project documentation
```

## Terraform Workflow

The documented infrastructure workflow is:

1. Configure local AWS credentials for Terraform.
2. Copy `infrastructure/terraform.tfvars.example` to `terraform.tfvars` and supply required values.
3. Run `terraform init`.
4. Run `terraform fmt -check` and `terraform validate`.
5. Review `terraform plan` before applying.
6. Configure Jenkins with the GitHub repository and root-level `Jenkinsfile`.
7. Push a source change and verify the pipeline and ECS deployments.

Actual `terraform.tfvars`, Terraform state files, plans, and local `.terraform/` files should remain excluded from Git.

## Lessons Learned

- How to orchestrate a full-stack deployment with independent frontend and backend services.
- How ALB path-based routing directs application and API traffic.
- How Jenkins automates testing, container builds, image publishing, and ECS deployments.
- How an EC2 instance profile provides AWS access to Jenkins.
- How Terraform organizes cloud infrastructure into reusable configuration.
- How to verify the deployment using ECS service status and ALB target health.

## Repository

[GitHub — eddydawn/techpathway-tech-challenge-2](https://github.com/eddydawn/techpathway-tech-challenge-2)

## Operational and Cost Notes

The demonstration environment includes EC2, ALB, ECS Fargate, ECR, and CloudWatch resources that can incur ongoing AWS charges. The project report noted that the environment existed at the time of submission.

**Do not run `terraform apply` against an existing environment without reviewing the plan.** Running `terraform destroy` deletes the provisioned infrastructure. Confirm the impact and any grading or project requirements before changing or removing resources.
