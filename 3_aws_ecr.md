# 3_aws_ecr.md

# 🐳 AWS ECR (Elastic Container Registry)

---

## 🔹 What is ECR?

- AWS-managed container registry service.
- **Purpose:** Store, manage, and share Docker images (private or public).

---

## 🔹 ECR Repository Types

- **Public:** Images can be publicly accessed by anyone (open source/community use).
- **Private:** Only allowed AWS IAM users can access repositories (company/internal use).

---

## 🔹 Private ECR Repository

**Steps:**

1. Go to AWS Console → ECR → Private repositories → Create repository
2. Give a repository name (e.g., myapp)
3. Go to IAM, create new user, add policies:
   - `AmazonEC2ContainerRegistryFullAccess`
   - `AmazonEC2ContainerRegistryReadOnlyAccess`
4. Configure AWS CLI:
aws configure

 
Enter keys, region.

**VS Code Steps to Push:**
docker build -t myapp .
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com
docker tag myapp:latest <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/myapp:latest
docker push <AWS_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/myapp:latest

 
---

## 🔹 Public ECR Repository

**Steps:**

1. ECR → Public repositories → Create repository
2. IAM user with ECR Public Full Access
3. AWS CLI config:
aws configure set region us-east-1

 
4. Build and push:
docker build -t mypublicapp .
aws ecr-public get-login-password --region us-east-1 | docker login --username AWS --password-stdin public.ecr.aws/<alias>
docker tag mypublicapp:latest public.ecr.aws/<alias>/mypublicapp:latest
docker push public.ecr.aws/<alias>/mypublicapp:latest

 
Pull with:
docker pull public.ecr.aws/<alias>/mypublicapp:latest

 

---

## 🔹 Summary Table

| Feature        | Private ECR                            | Public ECR                          |
|----------------|---------------------------------------|-------------------------------------|
| Access         | IAM users only                        | Everyone                            |
| Use Case       | Internal/company apps                 | Open source/sharing                 |
| Login Cmd      | aws ecr get-login-password            | aws ecr-public get-login-password   |
| Region         | Any                                   | us-east-1 only                      |
| Example URL    | <aws-id>.dkr.ecr.us-east-1.amazonaws.com/myapp | public.ecr.aws/alias/myapp         |

---

## 🔹 Flow Diagram

Local Machine (VS Code)
│
build + tag + push
▼
Private ECR (only with authentication)
│
AWS services (ECS, Lambda, etc) pull image