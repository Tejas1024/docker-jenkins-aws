# 4_aws_ecs_intro.md

# 🐳 AWS ECS (Elastic Container Service) — Introduction

---

## 🔹 What is ECS?

- Managed AWS container orchestration service
- Runs, manages, scales Docker containers on AWS
- ECS options: EC2-based (manual servers) or Fargate (serverless)

---

## 🔹 Key ECS Components

| Term              | Meaning                                                         |
|-------------------|-----------------------------------------------------------------|
| Cluster           | Logical group, "playground" for running containers              |
| Task Definition   | Blueprint for container, like a Compose file (image, ports, etc)|
| Task              | Actual running instance of a Task Definition                    |
| Service           | Keeps tasks running, restarts/scales containers as needed       |

---

## 🔹 ECS Architecture Example

+-------------------------------+
| ECS Cluster |
| +-------------+ +--------+ |
| | Node 1 | | Node 2 | |
| | Task 1 | | Task 3 | |
| | Task 2 | | Task 4 | |
| +-------------+ +--------+ |
+-------------------------------+

    
- Each node runs one or more tasks. ECS service keeps them running.

---

## 🔹 ECR Gallery Integration

- ECR public gallery lets you pull images for ECS directly.
- Typical workflow:
   1. **Build & push Docker image to ECR**
   2. **Create ECS Cluster**
   3. **Define Task** (choose which image, CPU, memory, ports)
   4. **Create Service** (runs and scales tasks)
   5. **ECS launches containers (on Fargate or EC2)**