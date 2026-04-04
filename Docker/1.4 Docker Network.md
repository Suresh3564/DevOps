# 🚀 Docker Networking – Complete Guide (Based on Labs)

## 👨‍💻 Author

Suresh Kumar
Linux | DevOps | Cloud Engineer

---

# 🧠 1. What is Docker Networking?

Docker networking is used to:

* Connect containers to each other
* Connect containers to host
* Connect containers to the internet

👉 By default, containers are isolated. Networking enables communication.

---

# 🔹 2. Types of Docker Networks

## 1. Bridge (Most Important)

* Default network
* Each container gets a private IP
* Uses NAT for external access
* Containers communicate using name or IP

```bash
docker network inspect bridge
```

---

## 2. Host

* Container shares host network
* No IP separation

```bash
docker run -d --network host nginx
```

✔ No port mapping required
❌ Port conflicts possible

---

## 3. None

* No networking

```bash
docker run -d --network none nginx
```

✔ Only localhost available
✔ Fully isolated

---

## 4. Overlay (Interview Important)

* Used in multi-host environments
* Docker Swarm / Kubernetes
* Connects containers across servers

---

# ⚙️ 3. Step-by-Step Commands (Hands-On)

## 🔹 Step 1: List Networks

```bash
docker network ls
```

---

## 🔹 Step 2: Create Custom Network

```bash
docker network create --driver bridge \
--subnet 172.30.0.0/16 \
--gateway 172.30.0.1 net1
```

---

## 🔹 Step 3: Inspect Network

```bash
docker network inspect net1
```

---

## 🔹 Step 4: Run Container in Network

```bash
docker run -d --name container1 --network net1 nginx
```

---

## 🔹 Step 5: Check Container IP

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container1
```

OR

```bash
docker exec -it container1 ip addr show eth0
```

---

## 🔹 Step 6: Create Second Network

```bash
docker network create \
--subnet 10.20.30.0/24 \
--gateway 10.20.30.1 net2
```

---

## 🔹 Step 7: Run Another Container

```bash
docker run -d --name container2 --network net2 nginx
```

---

## 🔹 Step 8: Connect Container to Multiple Networks

```bash
docker network connect net2 container1
```

👉 Now container1 has:

* net1 IP
* net2 IP

---

## 🔹 Step 9: Disconnect Network

```bash
docker network disconnect net1 container1
```

---

## 🔹 Step 10: Remove Networks

```bash
docker network rm net1 net2
```

---

# 🌐 4. How Containers Communicate

## 🔹 Same Network

```bash
docker exec -it container2 ping container1
```

✔ Works because:

* Same network
* Docker DNS resolves container names

---

## 🔹 Different Networks

❌ Not reachable

✔ Fix:

```bash
docker network connect net2 container1
```

---

## 🔹 External Access (Port Mapping)

```bash
docker run -d -p 8877:80 nginx
```

👉 Access:

```
http://localhost:8877
```

---

## 🔹 Host Network Case

```bash
docker run -d --network host nginx
```

✔ Uses host directly

---

# 🏗️ 5. Real-Time Example

## Scenario:

* container1 → backend
* container2 → frontend

✔ Same network → communication works

✔ Expose frontend:

```bash
docker run -d -p 8080:80 frontend
```

👉 Flow:
User → frontend → backend

---

# 🎯 6. Interview Questions & Answers

## Q1: What is bridge network?

👉 Default network where containers communicate using private IP and NAT.

---

## Q2: Bridge vs Host?

| Feature      | Bridge   | Host         |
| ------------ | -------- | ------------ |
| Isolation    | Yes      | No           |
| Port Mapping | Required | Not required |
| Performance  | Medium   | High         |

---

## Q3: How containers communicate?

👉 Same network + container name (Docker DNS)

---

## Q4: Can container connect to multiple networks?

👉 Yes:

```bash
docker network connect
```

---

## Q5: What is overlay network?

👉 Multi-host networking used in Docker Swarm / Kubernetes

---

# 🛠️ 7. Troubleshooting

## Issue 1: Containers not communicating

```bash
docker network inspect <network>
```

✔ Ensure both containers are in same network

---

## Issue 2: Port not working

```bash
docker ps
```

✔ Check port mapping

---

## Issue 3: Cannot delete network

```bash
docker network disconnect -f
```

---

## Issue 4: No internet inside container

```bash
ping google.com
```

✔ Check DNS / network

---

# 🎯 Final Conclusion

Docker networking enables communication between containers, host, and external systems. Understanding bridge, host, and overlay networks is essential for real-world DevOps and Kubernetes environments.

---
