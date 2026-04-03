🚀 Docker Networking (Based on Your Labs – Clean Explanation)
🧠 1. What is Docker Networking?

Docker networking is used to:

Connect containers to each other
Connect containers to host
Connect containers to internet

👉 By default, containers are isolated. Networking enables communication.

🔹 2. Types of Docker Networks
1. Bridge (Most Important)
Default network (bridge)
Each container gets private IP
Uses NAT for external access
Containers communicate using container name or IP

👉 Used in your lab:

docker network inspect bridge
2. Host
Container shares host network
No IP separation
docker run -d --network host nginx

✔ No port mapping needed
❌ Port conflicts possible

3. None
No networking at all
docker run -d --network none nginx

✔ Only loopback (localhost)
✔ Fully isolated

4. Overlay (Interview)
Used in multi-host (Docker Swarm / Kubernetes)
Connects containers across servers
⚙️ 3. Step-by-Step Commands (From Your Labs)
Step 1: List Networks
docker network ls

👉 Shows default networks: bridge, host, none
📌 From Lab

Step 2: Create Custom Network
docker network create --driver bridge \
--subnet 172.30.0.0/16 \
--gateway 172.30.0.1 net1

👉 Meaning:

bridge driver
custom IP range
custom gateway

📌 From Lab

Step 3: Inspect Network
docker network inspect net1

👉 Shows subnet, gateway, containers

Step 4: Run Container in Network
docker run -d --name container1 --network net1 nginx
Step 5: Check Container IP
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container1

OR:

docker exec -it container1 ip addr show eth0

📌 IP example: 172.30.x.x

Step 6: Create Second Network
docker network create \
--subnet 10.20.30.0/24 \
--gateway 10.20.30.1 net2
Step 7: Run Another Container
docker run -d --name container2 --network net2 nginx
Step 8: Connect Container to Multiple Networks
docker network connect net2 container1

👉 Now container1 has:

net1 IP
net2 IP
Step 9: Disconnect Network
docker network disconnect net1 container1
Step 10: Remove Networks
docker network rm net1 net2

📌 Must disconnect containers first

🌐 4. How Containers Communicate
🔹 Same Network (Internal Communication)
docker exec -it container2 ping container1

✔ Works because:

Same network
Docker DNS resolves container names
🔹 Different Networks

❌ Not reachable

✔ Fix:

docker network connect net2 container1
🔹 External Access (Port Mapping)
docker run -d -p 8877:80 nginx

👉 Access via:

http://localhost:8877

📌 From Lab

🔹 Host Network Case
docker run -d --network host nginx

✔ Directly uses host ports

🏗️ 5. Real-Time Example (From Your Lab)
Scenario:
container1 → backend
container2 → frontend

✔ Same network → communication works

✔ Expose frontend:

docker run -d -p 8080:80 frontend

👉 User → frontend → backend (internal network)

🎯 6. Interview Questions & Answers
Q1: What is bridge network?

👉 Default network where containers communicate using private IP and NAT.

Q2: Bridge vs Host?
Feature	Bridge	Host
Isolation	Yes	No
Port mapping	Required	Not required
Performance	Medium	High
Q3: How containers communicate?

👉 Same network + container name (DNS)

Q4: Can container connect to multiple networks?

👉 Yes:

docker network connect
Q5: What is overlay network?

👉 Multi-host container communication (used in Swarm/K8s)

🛠️ 7. Troubleshooting
Issue 1: Containers not communicating
docker network inspect <network>

✔ Ensure both in same network

Issue 2: Port not working
docker ps

✔ Check port mapping

Issue 3: Cannot delete network
docker network disconnect -f
Issue 4: No internet inside container
ping google.com

✔ Check DNS or network
