# 1_dockercompose_build_custom_image.md

# 🧱 Assignment: Host Static Website using Docker Compose

## 🔹 1️⃣ YAML File to Build Custom Docker Image

If an image isn't available locally, Docker Compose can build the image from your Dockerfile.

version: "3"
services:
nginx-container:
build: .
image: sample
ports:
- "1200:80"

 

- `build: .` → Build image from Dockerfile in current folder.
- `image: sample` → Name of resulting image.
- `ports: "1200:80"` → Host port 1200 maps to container port 80.

---

## 🔹 2️⃣ Directory Structure Example

sample/
├── Dockerfile
├── index.html
└── docker-compose.yml

 

---

## ✅ Step-by-Step

**1️⃣ Create folder and enter:**
mkdir sample
cd sample

 

**2️⃣ Create Dockerfile:**
FROM nginx
EXPOSE 80
COPY . /usr/share/nginx/html

 
- Uses nginx as base image.
- Exposes port 80.
- Copies local files into the Nginx HTML folder.

**3️⃣ Create docker-compose.yml** (see above).

**4️⃣ Build:**
docker compose build

 

**5️⃣ Check image:**
docker images

 

**6️⃣ Run:**
docker compose up

 
Visit: `http://localhost:1200`


**Custom Dockerfile Path:**
services:
nginx-container:
build:
context: ./path-of-dockerfile
dockerfile: Dockerfile.dev

 
- `context`: folder to use for build.
- `dockerfile`: which Dockerfile (if custom name).

**GitHub + Docker Compose Example:**
git clone <repo-url>
cd <repo-folder>
docker compose build
docker compose up

Visit http://localhost:8082