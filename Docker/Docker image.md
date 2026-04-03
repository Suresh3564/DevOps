# 🚀 Docker Images – Complete Guide (Based on Labs)

## 👨‍💻 Author

Suresh Kumar
Linux | DevOps | Cloud Engineer

---

# 🧠 1. What is Docker Image?

A Docker image is a **read-only template** used to create containers.

👉 It contains:

* Application code
* Dependencies
* OS libraries
* Configuration

---

# ⚙️ 2. Docker Image Lifecycle

```bash
Dockerfile → Build → Image → Run → Container
```

---

# 🔧 3. Common Dockerfile Instructions

| Instruction | Purpose                  |
| ----------- | ------------------------ |
| FROM        | Base image               |
| RUN         | Install packages         |
| COPY        | Copy files               |
| WORKDIR     | Set working directory    |
| EXPOSE      | Open port                |
| ENV         | Set environment variable |
| CMD         | Default command          |
| ENTRYPOINT  | Fixed command            |
| VOLUME      | Persistent storage       |

---

# 🧪 4. Lab Setup

```bash
mkdir docker-lab
cd docker-lab
```

---

# 🧩 5. Dockerfile 1 – Ubuntu Apache

## 📄 Dockerfile

```Dockerfile id="u1"
FROM ubuntu:22.04
ENV DEBIAN_FRONTEND=noninteractive
RUN apt update && apt install -y apache2
WORKDIR /var/www/html
COPY index.html .
EXPOSE 80
VOLUME ["/var/www/html"]
CMD ["apache2ctl", "-D", "FOREGROUND"]
```

---

## 📄 index.html

```html id="u2"
<html><body><h1>Ubuntu Apache Server</h1></body></html>
```

---

## 🚀 Build & Run

```bash id="u3"
docker build -f Dockerfile.ubuntu-apache -t ubuntu-apache:v1 .
docker tag ubuntu-apache:v1 suresh3564/ubuntu-apache:v1
docker login
docker push suresh3564/ubuntu-apache:v1
docker run -d -p 8080:80 --name ubuntu-apache ubuntu-apache:v1
```

---

# 🧩 6. Dockerfile 2 – CentOS HTTPD

```Dockerfile id="c1"
FROM quay.io/centos/centos:stream10
RUN dnf install -y httpd && dnf clean all
COPY index.html /var/www/html/
WORKDIR /var/www/html
EXPOSE 80
VOLUME ["/var/www/html"]
CMD ["/usr/sbin/httpd", "-D", "FOREGROUND"]
```

---

## 🚀 Build & Run

```bash id="c2"
docker build -f Dockerfile.centos-httpd -t centos-httpd:v1 .
docker tag centos-httpd:v1 suresh3564/centos-httpd:v1
docker push suresh3564/centos-httpd:v1
docker run -d -p 8081:80 --name centos-httpd centos-httpd:v1
```

---

# 🧩 7. Dockerfile 3 – Nginx

```Dockerfile id="n1"
FROM nginx:latest
WORKDIR /usr/share/nginx/html
COPY index.html .
EXPOSE 80
VOLUME ["/usr/share/nginx/html"]
CMD ["nginx", "-g", "daemon off;"]
```

---

## 🚀 Build & Run

```bash id="n2"
docker build -f Dockerfile.nginx -t custom-nginx:v1 .
docker tag custom-nginx:v1 suresh3564/custom-nginx:v1
docker push suresh3564/custom-nginx:v1
docker run -d -p 8082:80 --name custom-nginx custom-nginx:v1
```

---

# 🧩 8. Dockerfile 4 – Python Flask App

```Dockerfile id="p1"
FROM python:3.10-slim
ENV APP_HOME=/app
WORKDIR $APP_HOME
COPY app.py .
RUN pip install flask
EXPOSE 5000
CMD ["python", "app.py"]
```

---

## 📄 app.py

```python id="p2"
from flask import Flask
app = Flask(__name__)

@app.route('/')
def home():
    return "Hello from Flask running in Docker!"

if __name__ == "__main__":
    app.run(host='0.0.0.0', port=5000)
```

---

## 🚀 Build & Run

```bash id="p3"
docker build -f Dockerfile.python-flask -t python-flask:suresh .
docker tag python-flask:suresh suresh3564/python-flask:suresh
docker push suresh3564/python-flask:suresh
docker run -d -p 5000:5000 --name flask-app python-flask:suresh
```

---

# 🧩 9. Dockerfile 5 – Alpine Script

```Dockerfile id="a1"
FROM alpine:latest
WORKDIR /usr/local/bin
COPY hello.sh .
RUN chmod +x hello.sh
ENTRYPOINT ["./hello.sh"]
```

---

## 📄 hello.sh

```bash id="a2"
#!/bin/sh
echo "Hello from Alpine custom container!"
```

---

## 🚀 Run

```bash id="a3"
docker build -f Dockerfile.alpine-script -t alpine-script:suresh .
docker tag alpine-script:suresh suresh3564/alpine-script:suresh
docker push suresh3564/alpine-script:suresh
docker run --name alpine-hello alpine-script:suresh
```

---

# 🧹 10. Cleanup Commands

```bash id="cl1"
docker stop $(docker ps -q)
docker rm $(docker ps -aq)
docker rmi $(docker images -q)
docker image prune -a -f
```

---

# ✅ 11. Validation

## List Images

```bash id="v1"
docker images
```

## Running Containers

```bash id="v2"
docker ps
```

---

## 🌐 Access Applications

* Apache → http://localhost:8080
* HTTPD → http://localhost:8081
* Nginx → http://localhost:8082
* Flask → http://localhost:5000

---

# 🎯 12. Key Learnings

✔ How to write Dockerfiles
✔ Build & tag images
✔ Push images to Docker Hub
✔ Run containers with ports
✔ Use volumes in images

---

# 🔥 13. Interview Answer

**Q: What is Docker Image?**

A:
A Docker image is a read-only template used to create containers. It contains application code, dependencies, and configurations required to run an application.

---

# 🚀 Final Conclusion

Docker images are the foundation of containerization. Understanding how to build, tag, and push images is essential for DevOps and cloud environments.

---
