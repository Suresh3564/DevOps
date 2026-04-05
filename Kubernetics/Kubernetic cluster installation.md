# Kubernetes Installation Guide (Step-by-Step)

## 0) Set the static ip each ubuntu virtual machien
---

# ⚙️ 1. Master Node Configuration

Edit netplan file:

```bash id="m1"
vi /etc/netplan/50-cloud-init.yaml
```

Paste:

```yaml id="m2"
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.220.128/24
      nameservers:
        addresses: [8.8.8.8]
      routes:
        - to: default
          via: 192.168.220.2
```

Apply configuration:

```bash id="m3"
netplan apply
systemctl restart systemd-networkd
```

---

# ⚙️ 2. Worker Node 1 Configuration

```bash id="w1"
vi /etc/netplan/50-cloud-init.yaml
```

```yaml id="w2"
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.220.129/24
      nameservers:
        addresses: [8.8.8.8]
      routes:
        - to: default
          via: 192.168.220.2
```

Apply:

```bash id="w3"
netplan apply
systemctl restart systemd-networkd
```

---

# ⚙️ 3. Worker Node 2 Configuration

```bash id="w4"
vi /etc/netplan/50-cloud-init.yaml
```

```yaml id="w5"
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.220.130/24
      nameservers:
        addresses: [8.8.8.8]
      routes:
        - to: default
          via: 192.168.220.2
```

Apply:

```bash id="w6"
netplan apply
systemctl restart systemd-networkd
```


---

## 1) Set Hostname and Update Hosts File

### Set Hostnames

```bash
hostnamectl set-hostname "k8s-master.glotechcorp.com"
hostnamectl set-hostname "k8s-worker01.glotechcorp.com"
hostnamectl set-hostname "k8s-worker02.glotechcorp.com"

exec bash
```

### Update `/etc/hosts`

```bash
vi /etc/hosts
```

Add:

```bash
192.168.220.128 k8s-master.glotechcorp.com
192.168.220.129 k8s-worker01.glotechcorp.com
192.168.220.130 k8s-worker02.glotechcorp.com
```

---

## 2) Disable Swap and Configure Kernel

### Disable Swap

```bash
swapoff -a
sed -i '/\/swap\.img/s/^/#/' /etc/fstab
```

### Load Kernel Modules

```bash
modprobe overlay
modprobe br_netfilter
```

### Verify Modules

```bash
lsmod | egrep 'overlay|br_netfilter'
```

### Persist Modules

```bash
tee /etc/modules-load.d/k8s.conf <<EOF
overlay
br_netfilter
EOF
```

### Configure Network Settings

```bash
tee /etc/sysctl.d/kubernetes.conf <<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF
```

Apply:

```bash
sysctl --system
```

---

## 3) Install and Configure Containerd

### Install Dependencies

```bash
apt install -y curl gnupg2 software-properties-common apt-transport-https ca-certificates
```

### Add Docker Repository

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmour -o /etc/apt/trusted.gpg.d/containerd.gpg
add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```

### Install Containerd

```bash
apt update
apt install -y containerd.io
```

### Configure Containerd

```bash
containerd config default > /etc/containerd/config.toml
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml
```

### Restart Service

```bash
systemctl restart containerd
systemctl enable containerd
```

---

## 4) Add Kubernetes Repository

### Add Key

```bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.34/deb/Release.key | gpg --dearmor -o /etc/apt/keyrings/k8s.gpg
```

### Add Repo

```bash
echo 'deb [signed-by=/etc/apt/keyrings/k8s.gpg] https://pkgs.k8s.io/core:/stable:/v1.34/deb/ /' > /etc/apt/sources.list.d/k8s.list
```

---

## 5) Install Kubernetes Components

```bash
apt update
apt install -y kubelet kubeadm kubectl
```

### Hold Versions

```bash
apt-mark hold kubelet kubeadm kubectl
```

---

## 6) Initialize Kubernetes Cluster (Master Only)

```bash
kubeadm init --apiserver-advertise-address=192.168.220.128 --pod-network-cidr=192.168.0.0/16
```

---

## Configure kubectl (Master)

```bash
mkdir -p $HOME/.kube
cp /etc/kubernetes/admin.conf $HOME/.kube/config
chown $(id -u):$(id -g) $HOME/.kube/config
```

---

## 7) Join Worker Nodes

### Get Join Command (on Master)

```bash
kubeadm token create --print-join-command
```

### Run on Workers

```bash
kubeadm join <MASTER_IP>:6443 --token <TOKEN> \
--discovery-token-ca-cert-hash sha256:<HASH>
```

---

## 8) Verify Cluster

```bash
kubectl get nodes
kubectl cluster-info
```

---

## 9) Install Calico Network

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/calico.yaml
```

### Verify

```bash
kubectl get pods -n kube-system
```

---

## 10) Enable kubectl Auto-Completion

```bash
source <(kubectl completion bash)
```

##Check each cluster are running

```bash
kubectl get nodes
```

---

# End of Document
