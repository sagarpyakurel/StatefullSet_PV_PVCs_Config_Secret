# Kubernetes StatefulSet with Persistent Storage

Learn how to deploy **MySQL** on Kubernetes using **StatefulSets**, persistent storage, **ConfigMaps**, and **Secrets**.

---

## 📋 Quick Start Requirements

- **Docker** - Container runtime
- **kind** - Local Kubernetes cluster
- **kubectl** - Kubernetes CLI
- **1 EC2 instance** (t2.medium+) or local machine with 4GB RAM

---

## 🚀 Setup Guide (6 Simple Steps)

### **Step 1: Install Tools**

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Docker
sudo apt install -y docker.io
sudo usermod -aG docker $USER
newgrp docker

# Install kind
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64
chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind

# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl && sudo mv kubectl /usr/local/bin/

# Verify installations
docker --version && kind --version && kubectl version --client
```

### **Step 2: Create Kubernetes Cluster**

```bash
kind create cluster --config create_nodes_from_kind_config.yaml --name mycluster
kubectl get nodes  # Verify cluster is running
```

### **Step 3: Create Namespace**

```bash
kubectl apply -f namespace.yaml
kubectl get ns  # Verify namespace 'mysql' is created
```

### **Step 4: Add Secrets (passwords)**

```bash
kubectl apply -f secret.yaml
kubectl describe secret mysql-secret -n mysql
```

### **Step 5: Add ConfigMap (database settings)**

```bash
kubectl apply -f configmap.yaml
kubectl describe configmap mysql-config-map -n mysql
```

### **Step 6: Deploy MySQL StatefulSet**

```bash
kubectl apply -f statefulset_and_service.yaml
kubectl get all -n mysql  # View everything
kubectl get pvc -n mysql  # View persistent volumes
```

---

## 🔍 Verify Everything Works

```bash
# Check all resources
kubectl get pods,svc,pvc -n mysql

# View MySQL logs
kubectl logs mysql-statefulset-0 -n mysql

# Connect to MySQL
kubectl exec -it mysql-statefulset-0 -n mysql -- bash
# Inside pod:
mysql -u root -p
# Password: root
SHOW DATABASES;
```

---

## 📚 What Each Component Does

| Component | Purpose |
|-----------|---------|
| **Namespace** | Isolates resources in the `mysql` namespace |
| **Secret** | Stores the MySQL root password securely (base64 encoded) |
| **ConfigMap** | Stores the database name `devops` (non-sensitive config) |
| **StatefulSet** | Manages 2 MySQL pod replicas with stable names |
| **Service** | Provides DNS for pods to communicate |
| **PVC/PV** | Creates persistent storage for each pod (survives pod restarts) |

---

## 🧹 Cleanup

```bash
# Delete everything
kubectl delete -f statefulset_and_service.yaml
kubectl delete -f configmap.yaml
kubectl delete -f secret.yaml
kubectl delete -f namespace.yaml
kind delete cluster --name mycluster
```

---

## 💡 Key Concepts for Beginners

### **StatefulSet vs Regular Deployment**
- **StatefulSet**: For databases and apps that need storage (pods get stable names like `mysql-0`)
- **Deployment**: For stateless apps (pod names are random)

### **What is a Secret?**
- Stores sensitive data like passwords
- Base64 encoded (NOT encrypted by default)
- Keep production Secrets encrypted

### **What is a ConfigMap?**
- Stores non-sensitive configuration
- Use for database names, settings, config files

### **What is PVC/PV?**
- **PVC** = Storage request by a pod
- **PV** = Actual storage provided by cluster
- **volumeClaimTemplates** = StatefulSet automatically creates PVCs for each pod

### **How They Connect**
```
Secret (password) ──→┐
                     ├──→ StatefulSet Pod ←── PVC ←── PV (Storage)
ConfigMap (DB name)─→┘
```

---

## 📊 Useful Commands

```bash
# Cluster
kind get clusters
kubectl cluster-info

# Namespace & Context
kubectl get namespaces
kubectl config set-context --current --namespace=mysql

# Resources
kubectl get pods -n mysql -o wide
kubectl get pvc -n mysql
kubectl get secrets -n mysql
kubectl get configmaps -n mysql

# Debugging
kubectl describe pod mysql-statefulset-0 -n mysql
kubectl logs mysql-statefulset-0 -n mysql
kubectl exec -it mysql-statefulset-0 -n mysql -- bash
```

---

## 🔗 Files in This Repo

- **create_nodes_from_kind_config.yaml** - Defines 1 control plane + 2 worker nodes
- **namespace.yaml** - Creates the `mysql` namespace
- **secret.yaml** - Root password for MySQL
- **configmap.yaml** - Database name configuration
- **statefulset_and_service.yaml** - MySQL replicas + headless service

---

## ⚠️ Important Notes

1. This setup is for **learning only** — not production ready
2. Secrets in Kubernetes are **NOT encrypted by default**
3. Data persists in PVs even if pods crash
4. Each pod gets its own storage (no shared access)

---

## 📚 Learn More

- [Kubernetes StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Secrets & ConfigMaps](https://kubernetes.io/docs/concepts/configuration/secret/)
- [kind Documentation](https://kind.sigs.k8s.io/)
