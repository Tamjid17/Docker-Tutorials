# Docker Tutorial Repository  

This repository contains my practice work while learning **Docker**.

---

## 📘 What I Learned  
- What **Docker** is and how it works  
- Initializing Docker in a project  
- Writing and configuring a `docker-compose.yml` file  
- Using essential Docker commands  
- Working with **Docker Hub**  
- Using **Docker Compose** to manage services  
- Making Docker containers listen to code changes for development  
- How to use Docker Desktop app

---

## 🐳 What is Docker?  
Docker is a **containerization platform** that allows developers to package applications and their dependencies into lightweight, portable containers. Containers run consistently across different environments, making development, testing, and deployment faster and more reliable.  

---

## ⚡ Essential Docker Commands  

### Initialize Docker in a Project  
```bash
docker init
```

### Build an Image
```bash
docker build -t my-app .
```

### Run a Container  
```bash
docker run -d -p 3000:3000 image_name
```

### List Running Containers  
```bash
docker ps
```

### Stop a Container  
```bash
docker stop <container_id>
```

### Remove a Container  
```bash
docker rm <container_id>
```

### Remove an Image  
```bash
docker rmi <image_id>
```

### Start Docker Compose Services
```bash
docker compose up
```

### Stop Docker Compose Services 
```bash
docker compose down
```

### Push Image to Docker Hub 
```bash
docker push username/repository:tag
```

### Pull Image from Docker Hub 
```bash
docker pull username/repository:tag
```