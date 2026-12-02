# 🛒 Docker-Compose Dockerized Apache Web Server on AWS EC2 – FreshCart Grocery

## 📌 Project Overview

This project demonstrates deploying a responsive grocery store web application (**FreshCart Grocery**) using Docker and Docker Compose on an AWS EC2 instance.

An Ubuntu 22.04 Docker container is configured with the Apache2 web server to host the website. Docker Compose simplifies container creation, configuration, port mapping, and management.

This project provides hands-on experience with AWS EC2, Linux, Docker, Docker Compose, container management, and web server deployment.

## 🏗️ Architecture & Technology Stack

| Component | Details |
|---|---|
| Cloud Provider | AWS |
| Compute Service | Amazon EC2 |
| Instance Type | t3.micro |
| AWS Region | us-east-2 (Ohio) |
| Host Operating System | Linux |
| Container Platform | Docker |
| Container Orchestration | Docker Compose |
| Base Docker Image | Ubuntu 22.04 |
| Web Server | Apache2 |
| Application | FreshCart Grocery |
| Container Port | 80 |
| Host Port | 80 |
| Protocol | HTTP |

## 📂 Repository Structure

```text
docker-compose-container-orchestration/
│
├── compose.yaml       # Docker Compose configuration
├── index.html         # FreshCart Grocery frontend
└── README.md          # Project documentation
```

## ⚙️ Prerequisites

Before deploying this project, ensure you have:

1. An AWS EC2 instance running Linux.
2. Docker installed and running.
3. Docker Compose plugin installed.
4. SSH access to the EC2 instance.
5. EC2 Security Group allowing HTTP traffic on port 80.

## 🚀 Deployment Steps

### 1. Clone the Repository

Clone the project repository to your EC2 instance.

```bash
git clone https://github.com/Onkar-CloudOps/docker-compose-container-orchestration.git

cd docker-compose-container-orchestration
```

### 2. Verify Docker Installation

Check Docker and Docker Compose versions.

```bash
docker --version
docker compose version
```

Verify Docker service status:

```bash
sudo systemctl status docker
```

### 3. Configure Docker Compose

The `compose.yaml` file defines the Ubuntu container, Apache2 installation, port mapping, and web server startup configuration.

```yaml
services:
  ubuntu-apache:
    image: ubuntu:22.04
    container_name: ubuntu_apache_server
    ports:
      - "80:80"
    volumes:
      - ./index.html:/var/www/html/index.html:ro
    environment:
      - DEBIAN_FRONTEND=noninteractive
    command: >
      bash -lc "apt-get update &&
                apt-get install -y apache2 &&
                echo 'ServerName localhost' >> /etc/apache2/apache2.conf &&
                apachectl -D FOREGROUND"
```

**Configuration Explanation:**

- `image`: Uses Ubuntu 22.04 as the base image.
- `container_name`: Assigns a custom container name.
- `ports`: Maps EC2 host port 80 to container port 80.
- `volumes`: Mounts the local `index.html` file into Apache's document root as read-only.
- `environment`: Enables non-interactive package installation.
- `command`: Installs Apache2 and starts the web server in the foreground.

### 4. Start the Docker Container

Execute Docker Compose to create and start the service.

```bash
docker compose up -d
```

Check running containers:

```bash
docker ps
```

### 5. Verify Apache Web Server

Access the running container:

```bash
docker exec -it ubuntu_apache_server bash
```

Verify Apache configuration:

```bash
apachectl -t
```

Check website files:

```bash
ls -l /var/www/html/
```

Exit the container:

```bash
exit
```

### 6. Verify Port Mapping

Check whether port 80 is mapped correctly.

```bash
docker port ubuntu_apache_server
```

Expected mapping:

```text
80/tcp -> 0.0.0.0:80
```

### 7. Access the FreshCart Grocery Website

Open your browser and enter your EC2 Public IPv4 address.

**Application URL:**

http://77.113.103.142

You should see the FreshCart Grocery storefront hosted through Apache2 inside the Docker container.

## 🔐 AWS Security Group Configuration

Configure the following inbound rules in your EC2 Security Group.

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | Your IP |
| HTTP | TCP | 80 | 0.0.0.0/0 |

**Security Note:** Restrict SSH access to your trusted IP address. Public HTTP access is required if the website should be accessible to everyone.

## 📸 Project Screenshots

The following screenshots demonstrate the complete deployment process of FreshCart Grocery on AWS EC2 using Docker and Docker Compose.

### 1. AWS EC2 Instance Setup

![AWS EC2 Instance Setup](https://github.com/user-attachments/assets/64e66701-9c72-4e27-b74a-2a279dbfbf72)

### 2. Docker Images & Container Configuration

![Docker Images and Container](https://github.com/user-attachments/assets/f9334c11-c418-4b8e-ace3-100392a81b6d)

### 3. Docker Compose Configuration

![Docker Compose Configuration](https://github.com/user-attachments/assets/2975157f-cb45-43ce-b6ef-6486a2280e22)

### 4. Container Deployment & Port Mapping

![Container Deployment and Port Mapping](https://github.com/user-attachments/assets/338298e1-e141-4e87-8961-0fd86b20cf80)

### 5. Container Shell Access

![Container Shell Access](https://github.com/user-attachments/assets/0042cc0f-bb6f-45ef-816d-e3ef133f396c)

### 6. FreshCart Grocery Application

![FreshCart Grocery Application](https://github.com/user-attachments/assets/b29e2357-f8b4-4247-9358-7145fd6b3aff)

### 7. FreshCart Grocery – Live Website Verification

![FreshCart Grocery Live Website](https://github.com/user-attachments/assets/1f1080b0-632c-4171-9127-6a1e41250083)

## 🐳 Useful Docker Management Commands

| Action | Command |
|---|---|
| List all containers | `docker ps -a` |
| List running containers | `docker ps` |
| List Docker images | `docker images` |
| View container logs | `docker logs ubuntu_apache_server` |
| Follow container logs | `docker logs -f ubuntu_apache_server` |
| Access container shell | `docker exec -it ubuntu_apache_server bash` |
| Check port mapping | `docker port ubuntu_apache_server` |
| Stop services | `docker compose stop` |
| Start services | `docker compose start` |
| Restart services | `docker compose restart` |
| Stop and remove containers | `docker compose down` |

## 🎯 Key Learnings

Through this project, I gained hands-on experience in:

- Launching and configuring AWS EC2 instances.
- Installing and managing Docker on Linux.
- Working with Docker images and containers.
- Creating Docker Compose YAML configurations.
- Deploying Apache2 inside an Ubuntu container.
- Configuring host-to-container port mapping.
- Mounting host files into Docker containers using volumes.
- Managing containers through Docker CLI commands.
- Hosting and accessing web applications using an EC2 public IP.

## 🔮 Future Enhancements

- Build a custom Docker image using a Dockerfile.
- Push custom images to Docker Hub.
- Implement HTTPS using SSL/TLS.
- Configure CI/CD pipelines using Jenkins or GitHub Actions.
- Implement monitoring using AWS CloudWatch.
- Explore container orchestration using Amazon ECS or Kubernetes.

## 👨‍💻 Author

**Onkar Borse**

AWS Cloud & DevOps Engineer (Upskilling)

- GitHub: [Onkar-CloudOps](https://github.com/Onkar-CloudOps)

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.

**Technologies:** AWS | EC2 | Linux | Docker | Docker Compose | Ubuntu | Apache2
