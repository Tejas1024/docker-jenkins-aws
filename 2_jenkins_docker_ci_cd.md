# 2_jenkins_docker_ci_cd.md

# 🚀 Integrating Docker With Jenkins (CI/CD)

---

## 🔹 CI/CD Meaning

- **CI (Continuous Integration):** Automatically build/test on commit.
- **CD (Continuous Deployment):** Automatically deploy containers when code updates.

---

## ✅ Set Up Steps

**1️⃣ Install Docker Plugin in Jenkins**

- Jenkins Dashboard → Manage Jenkins → Manage Plugins → Install Docker plugin

---

**2️⃣ Create Jenkins Pipeline Job**

In Jenkins:
- New Item → Pipeline

Example Jenkinsfile:

pipeline {
agent any

 
stages {
    stage('Build Image') {
        steps {
            sh 'docker compose build'
        }
    }
    stage('Run Container') {
        steps {
            sh 'docker compose up -d'
        }
    }
}
}

 

- `sh 'docker compose build'` builds the Docker image.
- `sh 'docker compose up -d'` launches containers in detached mode.

---

## 🧩 Stage-by-Stage Pipeline

### (Full Example: Git Clone + Build + Run + Push to DockerHub)

pipeline {
agent any
stages {
stage('Git Cloning') {
steps {
git branch: 'main', url: 'https://github.com/username/repo.git'
}
}
stage('Build Image & Create Container') {
steps {
sh '''
docker build -t sample:latest .
docker run -d --name pipeline-container -p 8080:80 sample:latest
'''
}
}
stage('Push Image to DockerHub') {
steps {
sh '''
docker login -u your_dockerhub_username -p your_dockerhub_password
docker tag sample:latest your_dockerhub_username/sample:latest
docker push your_dockerhub_username/sample:latest
'''
}
}
}
}

 
---

## 📝 Manual Steps (Without Jenkins)

git clone <repo-url>
cd <repo-folder>
docker compose build
docker images
docker compose up

Visit the app at http://localhost:8082
 

---

## 📝 Folder for Multi-Dockerfile Projects

project-folder/
├── nodeapp/
│ └── Dockerfile
├── java/
│ └── Dockerfile
├── static-website/
│ └── Dockerfile
└── docker-compose.yml

 
- Jenkins or Compose can build each image as needed.
text