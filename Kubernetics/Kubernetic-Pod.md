# 🚀 Kubernetes Pod – Complete Guide

## 👨‍💻 Author

**Suresh Kumar**
Linux | DevOps | Cloud Engineer

---

# 🧠 1. Overview

## 📌 What is a Pod?

A **Pod** is the **smallest deployable unit in Kubernetes**.

It is a **wrapper around one or more containers** that share:

* Same **network (IP address & ports)**
* Same **storage (volumes)**
* Same **lifecycle**

👉 In simple terms:
A Pod = **Environment where containers run**

---

## ⚠️ Important Clarification

* ❌ Pod is NOT a container
* ✅ Pod contains container(s)

---

# 🏗️ 2. Architecture & Working

## 📌 Kubernetes Architecture

### 🔹 Control Plane (Master Node)

* API Server → Entry point (kubectl)
* Scheduler → Assigns Pods to Nodes
* Controller Manager → Maintains desired state
* etcd → Stores cluster data

### 🔹 Worker Node

* Kubelet → Runs Pods
* Container Runtime → containerd / Docker
* Kube-proxy → Networking

---

## 🔄 Pod Deployment Flow

1. User runs:

```bash
kubectl apply -f pod.yaml
```

2. API Server receives request
3. Scheduler selects node
4. Kubelet pulls image
5. Container starts
6. Pod gets IP

---

## 📄 Pod YAML Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
  labels:
    app: web
    tier: frontend
    owner: devops
spec:
  containers:
  - name: nginx-container
    image: nginx
    ports:
    - containerPort: 80
```

---

## 🔍 YAML Explanation

| Field      | Description            |
| ---------- | ---------------------- |
| apiVersion | Kubernetes API version |
| kind       | Resource type (Pod)    |
| metadata   | Name & labels          |
| spec       | Configuration          |
| containers | List of containers     |

---

# 🎯 3. Use Cases

## ✅ Common Use Cases

### 1. Single Container Application

* Example: nginx web server

### 2. Sidecar Pattern

* App container + logging container

### 3. Init Containers

* Setup tasks before main container

### 4. Batch Jobs

* Run scripts once and exit

---

# 🎯 4. Purpose of Pod

Pods exist to:

* Group containers together
* Share networking & storage
* Provide abstraction over containers
* Enable scaling via Deployments

---

# 🌍 5. Practical Examples

## ✅ Example 1: Web Server (Lab Example)

```bash
kubectl create -f firstpod.yaml
kubectl get pods -o wide
kubectl exec -it mypod -- bash
curl <pod-ip>
```

👉 This runs nginx and allows access via Pod IP

---

## ✅ Example 2: Microservices Architecture

* Pod 1 → Backend (Java)
* Pod 2 → Database (MySQL)
* Pod 3 → Frontend (React)

---

## ✅ Example 3: Logging Sidecar

* Container 1 → Application
* Container 2 → Logging agent (Fluentd)

---

## ⚠️ Important Note

Pod IP works only **inside cluster**

👉 For external access → use **Service**

---

# 🛠️ 6. Troubleshooting (Real Scenarios)

---

## 🔴 Issue 1: Pod Pending

```bash
kubectl get pods
```

### Reason:

* No resources
* Scheduler issue

### Fix:

```bash
kubectl describe pod mypod
```

---

## 🔴 Issue 2: CrashLoopBackOff

### Cause:

* Application crashing

### Debug:

```bash
kubectl logs mypod
```

---

## 🔴 Issue 3: ImagePullBackOff

### Cause:

* Wrong image name
* No internet
* Private repo issue

### Fix:

* Verify image
* Check registry access

---

## 🔴 Issue 4: Pod Not Accessible

### Cause:

* Using Pod IP externally

### Fix:

Create Service:

```yaml
type: NodePort
```

---

## 🔴 Issue 5: Exec Not Working

```bash
kubectl exec -it mypod -- bash
```

### Fix:

```bash
kubectl exec -it mypod -- sh
```

---

## 🔴 Issue 6: No Logs

### Cause:

* Wrong container
* No output from app

---

# 💼 7. Interview Questions & Answers

---

## ❓ Q1: What is a Pod?

👉 Smallest deployable unit in Kubernetes containing one or more containers.

---

## ❓ Q2: Can a Pod have multiple containers?

👉 Yes, but only if tightly coupled.

---

## ❓ Q3: Does Pod have its own IP?

👉 Yes, each Pod gets a unique IP.

---

## ❓ Q4: Why not use Pods directly in production?

👉 Pods are not self-healing.

✔️ Use:

* Deployment
* ReplicaSet

---

## ❓ Q5: Difference between Pod and Container?

| Pod                          | Container      |
| ---------------------------- | -------------- |
| Wrapper                      | Runs app       |
| Has IP                       | No IP          |
| Can have multiple containers | Single runtime |

---

## ❓ Q6: What happens if a Pod dies?

👉 It is NOT restarted automatically (unless managed by Deployment)

---

## ❓ Q7: How do you debug a Pod?

```bash
kubectl get pods
kubectl describe pod <name>
kubectl logs <name>
kubectl exec -it <name> -- sh
```

---

## ❓ Q8: How do Pods communicate?

👉 Using:

* Pod IP (internal)
* Services (recommended)

---

# 📌 Final Summary

* Pod = smallest Kubernetes unit
* Runs 1 or more containers
* Shares network & storage
* Not reliable alone → use Deployment
* Debug using logs & describe

---

# ✅ Lab Validation Checklist

✔ Pod created successfully
✔ Pod visible using `kubectl get pods -o wide`
✔ Labels verified
✔ Logs checked
✔ Pod accessed using exec
✔ Pod deleted successfully

---

# 🔚 End of Document
