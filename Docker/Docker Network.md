🚀 1. What is Docker Networking?

Docker networking allows containers to communicate:

With each other
With the host
With external internet

👉 By default, Docker isolates containers, but networking enables communication.

🧠 2. Types of Docker Networks (Concept)
🔹 Bridge Network (Default & Most Important)
4
Default network: bridge
Each container gets private IP
Uses docker0 interface on host

👉 From your lab:

docker network inspect bridge

📌 Key Points:

Containers communicate using IP or container name
NAT is used for external access
Most commonly used in real-time projects
🔹 Host Network
4

👉 From your lab:

docker run -it -d --name nginx-host-container --network host nginx

📌 Concept:

Container shares host IP directly
No isolation

✔ Advantage:

High performance (no NAT)

❌ Disadvantage:

Port conflicts possible
🔹 None Network
4

👉 From your lab:

docker run -it -d --name nginx-none --network none nginx

📌 Concept:

No network access
Only loopback interface

✔ Used for:

Security testing
Fully isolated containers
🔹 Overlay Network (Interview Important)
4

📌 Concept:

Used in Docker Swarm / Kubernetes
Connects containers across multiple hosts

✔ Real-time:

Microservices across servers
⚙️ 3. Step-by-Step Commands (From Your Labs)
🧩 Step 1: List Networks
docker network ls

👉 Shows:

bridge
host
none

📌 From Lab: default networks visible

🧩 Step 2: Create Custom Network
docker network create --driver bridge \
--subnet 172.30.0.0/16 \
--gateway 172.30.0.1 net1

📌 Meaning:

--driver bridge → bridge network
--subnet → IP range
--gateway → network gateway

👉 From Lab1

🧩 Step 3: Inspect Network
docker network inspect net1

📌 Shows:

subnet
gateway
connected containers
🧩 Step 4: Run Container in Network
docker run -d --name container1 --network net1 nginx

📌 Meaning:

Attach container to net1
🧩 Step 5: Check Container IP
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container1

OR inside container:

ip addr show eth0

📌 From Lab: IP like 172.30.0.2

🧩 Step 6: Create Another Network
docker network create --subnet 10.20.30.0/24 --gateway 10.20.30.1 net2
🧩 Step 7: Multi-Network Connection
docker network connect net2 container1

📌 Important:

One container → multiple networks
Gets multiple IPs
🧩 Step 8: Disconnect Network
docker network disconnect net1 container1
🧩 Step 9: Remove Network
docker network rm net1 net2

📌 Must disconnect containers first

🌐 4. How Containers Communicate
🔹 Internal Communication (Same Network)

👉 From Lab:

docker exec -it container2 ping container1

✔ Works because:

Same network
Docker DNS resolves names

📌 Note:

Use container name, not IP
🔹 Different Network Communication

❌ Won’t work by default

✔ Solution:

docker network connect net2 container1
🔹 External Communication

👉 From Lab:

-p 8877:80

📌 Meaning:

Host port 8877 → container port 80

✔ Access via:

http://localhost:8877
🔹 Host Network Case

👉 No port mapping needed:

--network host
🏗️ 5. Real-Time Example (Based on Your Lab)
Scenario:
container1 → Backend
container2 → Frontend

✔ Both in same network → communication works

✔ Expose frontend:

docker run -d -p 8080:80 frontend

👉 Users access frontend → frontend talks to backend internally

🎯 6. Interview Questions & Answers
❓ Q1: What is Docker bridge network?

👉 Default network that allows containers to communicate on same host using private IP.

❓ Q2: Difference between bridge and host?
Feature	Bridge	Host
Isolation	Yes	No
Performance	Medium	High
Port mapping	Required	Not required
❓ Q3: How containers communicate?

👉 Using:

Same network
Container name (DNS)
❓ Q4: Can one container connect to multiple networks?

👉 Yes:

docker network connect
❓ Q5: What is overlay network?

👉 Multi-host networking used in Swarm/Kubernetes

🛠️ 7. Troubleshooting Scenarios
❌ Issue 1: Containers not communicating

✔ Check:

docker network inspect <network>

✔ Fix:

Ensure both in same network
❌ Issue 2: Port not accessible

✔ Check:

docker ps

✔ Fix:

Ensure -p mapping exists
❌ Issue 3: Wrong IP/Subnet

✔ Check:

docker network inspect

✔ Fix:

Recreate network
❌ Issue 4: Cannot delete network

✔ Error:

network in use

✔ Fix:

docker network disconnect -f
❌ Issue 5: No internet inside container

✔ Fix:

ping google.com

If fails:

DNS issue
Check /etc/resolv.conf
