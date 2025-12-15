---
title: "Introduction to Docker :  Simple Explanation with VM Comparison"
datePublished: Sun Dec 14 2025 16:17:19 GMT+0000 (Coordinated Universal Time)
cuid: cmj5xha6e000202kzfcv47mbj
slug: cg
cover: https://cdn.hashnode.com/res/hashnode/image/upload/v1765717917284/418fe50f-1f0e-4218-a60d-9a5d46a6bfbc.jpeg
tags: docker, devops, dockerfile

---

# 🔹 **What is Docker?**

A **Docker file** is a simple text file that contains step-by-step instructions to build a Docker image.  
It tells Docker **what base system to use**, **what software to install**, **which files to copy**, and **how to run the application** inside a container.

# 🔹 **What is a Virtual Machine (VM)?**

* A VM runs on a **host machine** using a **hypervisor** (such as VMware, VirtualBox, or Hyper-V).
    
* Each VM has its **own operating system** and is isolated from other VMs.
    
* Multiple VMs can run on a single physical server.
    
* If one VM crashes, it does **not affect** other VMs or the host.
    

This makes VMs **heavyweight** — consuming more resources and taking longer to boot.

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1765727383791/52f8cf22-1939-4d9d-a2ac-aeefe9d4d99f.jpeg align="center")

# 🔹 **Why the Shift from VMs to Docker?**

* **Lightweight**: Containers share the host OS kernel, unlike VMs that need a full OS.
    
* **Speed**: Containers start in seconds; VMs take minutes.
    
* **Efficiency**: Containers use fewer resources, allowing higher density on the same hardware.
    
* **Portability**: Docker images run anywhere without “works on my machine” issues.
    
* **DevOps Friendly**: Perfect for microservices, CI/CD pipelines, and cloud-native apps.
    

# **⚙️ Installing Docker on Ubuntu (Official Script)**

## 1\. Update the system

Always update packages first.

```plaintext
 sudo apt update
```

---

## 2\. Install Docker

Install Docker using Ubuntu’s package manager (easy and reliable).

```plaintext
sudo apt install docker.io -y
```

---

## 3\. Start and enable Docker

Start Docker service and enable it to run on boot.

```plaintext
sudo systemctl start docker
sudo systemctl enable docker
```

---

## 4\. Verify Docker installation

Check Docker version.

```plaintext
docker --version
```

Run a test container.

```plaintext
sudo docker run hello-world
```

If you see a **Hello from Docker!** message, Docker is installed correctly.

---

## 5\. Run Docker without sudo (Important)

By default, Docker requires `sudo`. Add the Ubuntu user to the Docker group.

```plaintext
sudo usermod -aG docker ubuntu
```

Apply changes:

```plaintext
newgrp docker
```

Now test without sudo:

```plaintext
docker ps
```

---

## 6\. (Optional) Check Docker status

```plaintext
systemctl status docker
```

# 🔹Docker Architecture

![](https://cdn.hashnode.com/res/hashnode/image/upload/v1765728068757/31e3ba87-929f-473e-96ee-dbea72b92901.jpeg align="center")

# ***Docker architecture explanation***

1. **Client:** You run Docker commands via CLI (docker) or tools that call the Docker API.
    
2. **API request:** The client sends REST API requests to the Docker daemon (dockerd).
    
3. **Daemon:** Dockerd listens, orchestrates images, containers, networks, and volumes.
    
4. **Engine components:** Dockerd uses containerd, which uses runc to create/execute containers.
    
5. **Registry:** The daemon pulls images from registries (e.g., Docker Hub) when needed.
    
6. **Image:** An image (layered filesystem) is the template used to create containers.
    
7. **Container runtime:** The engine starts an isolated process from the image with namespaces and cgroups.
    
8. **Networking:** Docker sets up networks (bridge by default), IPs, and port mappings for containers.
    
9. **Storage:** Writable container layers and persistent volumes handle data and state.
    
10. **Host OS:** Containers share the host kernel, making them lightweight and fast to start.