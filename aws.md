# Engineering Case Study  
## Production-Style Containerized Backend Deployment on AWS

This project explores how a containerized backend service behaves when deployed in a production-style AWS environment.

Instead of using simplified tutorials or serverless abstractions, the deployment intentionally used **Amazon ECS with the EC2 launch type** to expose real infrastructure behavior such as container scheduling, host resource constraints, networking configuration, and load balancer integration.

The system deploys a **Dockerized Node.js backend** behind an **Application Load Balancer**, using **Amazon ECR as the image registry** and **CloudWatch for observability**.

The goal of this project was not only to deploy a service, but to understand:

- how container schedulers place workloads on infrastructure
- how load balancers route traffic to containerized services
- how IAM enables secure container execution
- how infrastructure failures manifest and how to debug them

---

# Skills Demonstrated

### Backend
- Node.js
- Express
- Stateless API design
- Container-ready application architecture

### DevOps
- Docker containerization
- AWS ECS container orchestration
- Amazon ECR image registry
- Application Load Balancer configuration
- IAM role-based container execution
- CloudWatch observability

### Infrastructure
- Container scheduling mechanics
- Load balancer routing behavior
- Deployment pipelines
- Infrastructure capacity constraints

### Debugging
- Cross-architecture container compatibility issues
- ECS scheduling failures
- Load balancer health check misconfiguration
- Runtime module system crashes

---

# Key Engineering Challenges

During deployment several real-world infrastructure failures were encountered and resolved.

1. **Cross-Architecture Docker Builds**

Local development occurred on **Apple Silicon (ARM64)** while AWS EC2 instances run **x86_64**.

This caused the container to fail with:

```
exec format error
```

The issue was resolved using multi-architecture builds:

```
docker buildx build --platform linux/amd64
```

---

2. **ECS Scheduling Failure**

Tasks initially remained stuck in **PROVISIONING** because the requested memory exceeded the available capacity on the `t2.micro` instance.

This required adjusting task resource reservations and demonstrated **ECS bin-packing scheduling behavior**.

---

3. **Load Balancer Health Check Failure**

Initial configuration used an **IP-based target group**, which failed because the ECS service used **bridge networking mode**.

The correct solution was switching to an **instance-based target group**, allowing the ALB to route traffic to the host port.

---

4. **Runtime Module Crash**

The container failed at runtime due to ES module configuration.

Error:

```
Cannot use import statement outside a module
```

Resolved by adding:

```
"type": "module"
```

to `package.json`.

---

5. **Image Cache Behavior in ECS**

Updating the container image using the same tag did not trigger redeployment because ECS reused the cached image.

Resolution:

- create a new **task definition revision**
- or use **versioned image tags**

This demonstrated ECS deployment immutability behavior.

---

# Outcome

The final system successfully deployed a **production-style containerized backend service** on AWS with:

- Amazon ECS (EC2 launch type)
- Amazon ECR private image registry
- Application Load Balancer
- CloudWatch logging
- IAM execution roles

The project demonstrates an understanding of **container orchestration, infrastructure debugging, and cloud-native deployment practices** rather than simple tutorial-based deployment.

# Production-Style Containerized Backend Deployment on AWS  
Docker · ECS (EC2) · ECR · ALB · AWS Elastic Beanstalk (EB) · IAM · CloudWatch · CI/CD · Autoscaling

---

## Project Intent

This project was built to understand how production backend services are deployed, orchestrated, secured, and exposed in AWS — beyond tutorials.

Instead of relying on high-level abstractions, I deployed a containerized Node.js backend using:

- Amazon ECS (EC2 launch type)
- Amazon ECR (private image registry)
- Application Load Balancer
- IAM roles for secure image pulls
- CloudWatch for observability

The goal was not just deployment — but deep architectural understanding of:

- Container orchestration behavior  
- AWS networking internals  
- Load balancer routing logic  
- IAM-based secure image delivery  
- Failure recovery patterns  
- CI/CD deployment mechanics  
- Resource constraints & scheduling  

---

#  Architecture Overview

## High-Level Flow

Internet Client  
↓  
Application Load Balancer (HTTP :80)  
↓  
Target Group (Instance-based, Port 3000)  
↓  
ECS Service (desired count = 1)  
↓  
ECS Task (Docker container)  
↓  
EC2 (t2.micro, ECS-optimized AMI)  
↓  
ECR (Private Image Registry)  
↓  
CloudWatch Logs  

---

##  Why ECS (EC2 Launch Type)?

Chose ECS EC2 launch type instead of Fargate to:

- Understand container scheduling mechanics  
- Control instance sizing and resource allocation  
- Observe bin-packing behavior  
- Debug CPU/memory placement issues  
- Experience real infrastructure constraints  

This exposed deeper production concepts like:

- Task placement failures  
- Resource reservation limits  
- Host port conflicts  
- Cluster capacity bottlenecks  

---

# Backend Application

### Stack

- Node.js  
- Express  
- ES Modules  
- Dockerized runtime  

### Key Backend Decisions

- Server bound to 0.0.0.0 for container compatibility  
- Port externalized via process.env.PORT  
- Stateless architecture for horizontal scaling  
- No hardcoded credentials  

---

# 🐳 Containerization Strategy

## Multi-Architecture Build Challenge

Local machine: Apple Silicon (ARM64)  
Target environment: AWS EC2 (x86_64)

Initial deployment failed with:

exec format error

### Root Cause

Docker image built for ARM architecture incompatible with EC2.

### Fix

docker buildx build --platform linux/amd64 -t ecs-backend:prod .

This ensured production compatibility.

---

#  Amazon ECR

Used ECR as a private registry for:

- Secure image storage  
- IAM-controlled access  
- ECS-native integration  

### Why ECR instead of Docker Hub?

- Private by default  
- IAM-based authentication  
- Faster internal AWS pulls  
- No public rate limits  

---

# ⚙ ECS Cluster Design

- ECS Cluster with self-managed EC2 instances  
- ECS-optimized Amazon Linux AMI  
- Instance type: t2.micro (intentionally resource-constrained)  
- CloudWatch logging enabled  

---

#  Task Definition Engineering

Configured:

- Explicit CPU & memory allocation  
- Port mapping (3000:3000)  
- AWS logs driver  
- Execution role for ECR pull  

---

##  Real Issue Encountered

### Task stuck in PROVISIONING

Cause:  
Task requested more memory than available on t2.micro.

Resolution:  
Adjusted task memory to fit host capacity.

This demonstrated ECS scheduling (bin-packing) mechanics.

---

#  ECS Task vs Service

### Task
- One-time container execution  
- No recovery  
- No scaling  

### Service
- Maintains desired count  
- Replaces failed tasks  
- Integrates with load balancer  
- Enables rolling updates  

Used ECS Service to ensure:

- Automatic restart on failure  
- Stable ALB registration  
- High availability semantics  

---

#  Load Balancer & Networking

Configured:

- Internet-facing Application Load Balancer  
- HTTP listener on port 80  
- Target group mapped to port 3000  

### Networking Insight

Using bridge network mode required:

- Instance-based target group  
- Not IP-based  

Containers in bridge mode share host networking, so IP targets caused health check failures.

---

# 🔐 IAM Design

Implemented:

- ECS Task Execution Role  
- ECR pull permissions  
- CloudWatch log permissions  

No static credentials embedded.

Demonstrated:

- Principle of least privilege  
- Role-based container execution  

---

#  Observability

Used CloudWatch logs to debug:

- Container startup crashes  
- ES module misconfiguration  
- Exit code 255 errors  

Example failure:

Cannot use import statement outside a module

Fix:

Add "type": "module" inside package.json

---

#  CI/CD Experience

Implemented Docker-based CI/CD simulation for:

- Automated image build  
- Tagging strategy  
- Registry push  
- Deployment workflow  

### Key Insight

ECS does NOT automatically pull a new image if the tag remains unchanged.

Requires:

- New task definition revision  
OR  
- Versioned image tags  

This reinforced image immutability principles.

---

#  Autoscaling Exploration

Explored:

- Auto Scaling Groups backing ECS  
- Instance scaling concepts  
- Desired / min / max configuration  

Understood:

- Difference between scaling infrastructure vs scaling containers  
- How ECS services depend on ASG capacity  

---

#  Failure Case Studies

1. Architecture Mismatch  
ARM64 image on x86 EC2 → exec format error

2. Scheduling Constraint  
Memory request > host capacity → Task stuck in provisioning

3. Networking Misconfiguration  
IP target group used with bridge mode → ALB unhealthy

4. ES Module Crash  
Missing "type": "module" → Exit 255

5. Image Cache Issue  
Re-pushed latest tag → ECS reused cached image  
Solution: New revision or versioned tags

---

#  How to Reproduce This Deployment

Although the original AWS environment was decommissioned (to avoid Free Tier costs), the deployment process is fully reproducible.

## Step 1: Clone Repository

git clone <repo-url>  
cd project  

## Step 2: Run Locally (Containerized)

docker build -t ecs-backend .  
docker run -p 3000:3000 ecs-backend  

Visit:

http://localhost:3000

## Step 3: Simulate Production Build (AWS-Compatible)

docker buildx build --platform linux/amd64 -t ecs-backend:prod .

## Step 4: AWS Deployment (Conceptual Steps)

1. Create ECR repository  
2. Authenticate Docker to ECR  
3. Push image  
4. Create ECS cluster (EC2 launch type)  
5. Define Task Definition (CPU/memory tuned)  
6. Create ECS Service (desired count ≥ 1)  
7. Attach Application Load Balancer  
8. Configure instance-based target group (bridge mode)  
9. Enable CloudWatch logging  

---

#  Cost Awareness

- Operated within AWS Free Tier limits  
- Managed resource teardown to prevent billing  
- Understood AWS account lifecycle and suspension behavior  

---

#  Competencies Demonstrated

### Backend

- Stateless API design  
- Container-ready architecture  
- Port abstraction  
- Production runtime compatibility  

### DevOps

- Container orchestration  
- Image registry management  
- Load balancing  
- Infrastructure debugging  
- IAM role design  
- Scheduling & capacity reasoning  
- CI/CD workflow understanding  

---

#  What This Project Proves

- Ability to deploy backend services in production-like environments  
- Deep understanding of ECS internals  
- Real-world debugging capability  
- Infrastructure reasoning under constraints  
- Secure cloud-native deployment practices  

---

#  Future Enhancements

- Blue/Green deployment  
- Infrastructure as Code (Terraform)  
- ECS Fargate comparison  
- Kubernetes (EKS) implementation  
- Canary deployments  

---

#  Final Note

This project reflects hands-on experience deploying and debugging containerized backend systems in AWS including architectural mistakes and their resolution.

It demonstrates production-oriented engineering practice rather than tutorial replication.

---

# ☁ Additional AWS Deployment Experiments

Alongside the ECS deployment, several additional AWS deployment patterns were explored to understand different infrastructure models and trade-offs.

---

## Elastic Beanstalk Deployment

Deployed Node.js applications using **AWS Elastic Beanstalk** to understand Platform-as-a-Service deployment workflows.

Key learnings:

- Application packaging using Dockerrun.aws.json
- Environment provisioning (EC2 + Load Balancer managed by Beanstalk)
- Versioned deployments and rollback capability
- Automatic infrastructure management by Beanstalk
- Understanding differences between PaaS vs container orchestration

This helped compare:

Elastic Beanstalk → Managed PaaS  
ECS → Container orchestration platform

---

## Amazon S3 Static Hosting

Explored S3 for **static web hosting**.

Use cases:

- Hosting static frontend assets
- Understanding bucket policies and public access controls
- Static site configuration
- CDN compatibility with CloudFront

Key concepts learned:

- Static vs server-based hosting
- Object storage architecture
- Public vs private bucket security

---

## EC2-Based Docker Deployment

Before using ECS, backend services were deployed directly on **EC2 instances using Docker**.

Workflow:

1. Build Docker image locally
2. Push code to GitHub
3. SSH into EC2 instance
4. Pull updates
5. Restart containers

This helped understand:

- Manual container lifecycle management
- Instance-level deployment responsibility
- Differences between EC2-managed containers vs ECS orchestration

---

## GitHub Actions → EC2 CI/CD

Implemented CI/CD pipeline to automate deployments.

Pipeline flow:

GitHub Push  
↓  
GitHub Actions Build  
↓  
Docker Build  
↓  
SSH into EC2  
↓  
Container Restart

This demonstrated:

- SSH-based deployment automation
- Secure key handling
- Remote Docker execution
- CI/CD pipeline structuring

---

## Next.js Deployment Considerations

Explored deployment strategies for **Next.js applications on AWS**.

Key observations:

- S3 only supports static hosting (no SSR)
- SSR requires compute layer (EC2 / containers / serverless)
- Containerized Next.js deployment works well with ECS
- Static builds can be hosted via S3 + CDN

---

#  AWS Services Explored

Through these experiments, the following AWS services were used or studied:

- ECS
- EC2
- ECR
- Application Load Balancer
- IAM
- CloudWatch
- Elastic Beanstalk
- S3
- Auto Scaling Groups

---

#  Deployment Models Compared

| Deployment Model | Infrastructure Control | Complexity | Use Case |
|------------------|-----------------------|-----------|----------|
| S3 Static Hosting | Minimal | Low | Static sites |
| Elastic Beanstalk | Managed | Medium | Simple backend apps |
| EC2 + Docker | Full control | Medium | Small-scale deployments |
| ECS | High control | High | Production container orchestration |

---

#  Key Infrastructure Understanding

These deployments helped build understanding of:

- Infrastructure abstraction layers in AWS
- Container orchestration vs managed PaaS
- Static vs server-based web hosting
- Deployment automation workflows
- Scaling infrastructure vs scaling containers

---

# Some example Screenshots
![alt text](/screenshots/image.png)
![alt text](/screenshots/image-1.png)
![alt text](/screenshots/image-2.png)
![alt text](/screenshots/image-3.png)
![alt text](/screenshots/image-4.png)
![alt text](/screenshots/image-5.png)
![alt text](/screenshots/image-6.png)
![alt text](/screenshots/image-7.png)
![alt text](/screenshots/image-8.png)
![alt text](/screenshots/image-9.png)
![alt text](/screenshots/image-10.png)
![alt text](/screenshots/image-11.png)
![alt text](/screenshots/image-12.png)
![alt text](/screenshots/image-13.png)
![alt text](/screenshots/image-14.png)
![alt text](/screenshots/image-15.png)
![alt text](/screenshots/image-16.png)
![alt text](/screenshots/image-17.png)
![alt text](/screenshots/image-18.png)
![alt text](/screenshots/image-19.png)
![alt text](/screenshots/image-20.png)
![alt text](/screenshots/image-21.png)
![alt text](/screenshots/image-22.png)
![alt text](/screenshots/image-23.png)
![alt text](/screenshots/image-24.png)