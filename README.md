# StatefulSet with PersistentVolumes, ConfigMaps & Secrets

This project demonstrates a complete Kubernetes setup for deploying MySQL using **StatefulSets** with persistent storage, ConfigMaps, and Secrets.

---

## 📋 Prerequisites

### Required Tools:
- **Docker** - Container runtime
- **kind** - Kubernetes IN Docker
- **kubectl** - Kubernetes command-line tool

### System Requirements:
- **1 EC2 Instance** (t2.medium or larger recommended)
- Ubuntu 20.04 or later
- At least 4GB RAM and 20GB disk space

---

## 🚀 Implementation Guide

### **STEP 1: Setup EC2 Instance & Install Tools**

#### 1.1 Update System
```bash
sudo apt update && sudo apt upgrade -y
```

#### 1.2 Install Docker
```bash
sudo apt install -y docker.io
sudo usermod -aG docker $USER
newgrp docker
```

#### 1.3 Install kind
```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

#### 1.4 Install kubectl
```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
```

#### 1.5 Verify Installations
```bash
docker --version
kind --version
kubectl version --client
```

---

### **STEP 2: Create Kubernetes Cluster using kind**

#### 2.1 Create Cluster from kind Configuration
```bash
kind create cluster --config create_nodes_from_kind_config.yaml --name mycluster
```

**What this does:**
- Creates 1 **Control Plane** node
- Creates 2 **Worker** nodes
- Maps ports 80 and 443 for ingress

#### 2.2 Verify Cluster is Running
```bash
kubectl get nodes
```

**Expected Output:**
```
NAME                     STATUS   ROLES           AGE   VERSION
mycluster-control-plane  Ready    control-plane   1m    v1.31.2
mycluster-worker         Ready    <none>          1m    v1.31.2
mycluster-worker2        Ready    <none>          1m    v1.31.2
```

---

### **STEP 3: Create Namespace**

#### 3.1 Apply Namespace
```bash
kubectl apply -f namespace.yaml
```

**What it creates:**
- A dedicated namespace named `mysql`
- All subsequent resources will be isolated in this namespace

#### 3.2 Verify Namespace
```bash
kubectl get namespaces
kubectl get ns -o wide
```

---

### **STEP 4: Create Secret (for sensitive data)**

#### 4.1 Understand Secrets
> **Secrets** store sensitive data like passwords in **base64 encoded format** (NOT encrypted by default)

#### 4.2 Apply Secret
```bash
kubectl apply -f secret.yaml
```

**What it contains:**
- `mysqlrootpassword`: root password (base64 encoded: `cm9vdAo=` = "root")

#### 4.3 Verify Secret
```bash
kubectl get secrets -n mysql
kubectl describe secret mysql-secret -n mysql
```

#### 4.4 View Secret Value (Decoded)
```bash
kubectl get secret mysql-secret -n mysql -o jsonpath='{.data.mysqlrootpassword}' | base64 -d
```

---

### **STEP 5: Create ConfigMap (for non-sensitive configuration)**

#### 5.1 Understand ConfigMaps
> **ConfigMaps** store non-sensitive configuration data in key-value pairs

#### 5.2 Apply ConfigMap
```bash
kubectl apply -f configmap.yaml
```

**What it contains:**
- `mysqldatabasename`: Database name = `devops`

#### 5.3 Verify ConfigMap
```bash
kubectl get configmaps -n mysql
kubectl describe configmap mysql-config-map -n mysql
```

---

### **STEP 6: Create StatefulSet with Persistent Volumes**

#### 6.1 Understand StatefulSet with PV/PVC
> **StatefulSet** manages stateful applications with:
> - **PersistentVolumeClaims (PVCs)**: Requests for storage
> - **Persistent Volumes (PVs)**: Actual storage provided by cluster

#### 6.2 Apply StatefulSet & Service
```bash
kubectl apply -f statefulset_and_service.yaml
```

**What it creates:**
- **Headless Service** (`mysql-service`): DNS for StatefulSet pods
- **StatefulSet** (`mysql-statefulset`): 2 MySQL pod replicas

#### 6.3 Verify Deployment
```bash
kubectl get statefulsets -n mysql
kubectl get pods -n mysql
kubectl get svc -n mysql
kubectl get pvc -n mysql
kubectl get pv
```

---

## 🔗 How Components are Linked

### **Data Flow Diagram:**

```
┌─────────────────────────────────────────────────────────────────┐
│                         StatefulSet                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              MySQL Pod Replicas                          │   │
│  ├──────────────────────────────────────────────────────────┤   │
│  │                                                            │   │
│  │  Environment Variables:                                  │   │
│  │  ┌─────────────────────────────────────────────────────┐ │   │
│  │  │ MYSQL_ROOT_PASSWORD                                │ │   │
│  │  │ ↓ (references)                                     │ │   │
│  │  │ Secret: mysql-secret                              │ │   │
│  │  │ Key: mysqlrootpassword                            │ │   │
│  │  └─────────────────────────────────────────────────────┘ │   │
│  │                                                            │   │
│  │  ┌─────────────────────────────────────────────────────┐ │   │
│  │  │ MYSQL_DATABASE                                      │ │   │
│  │  │ ↓ (references)                                     │ │   │
│  │  │ ConfigMap: mysql-config-map                       │ │   │
│  │  │ Key: mysqldatabasename (value: devops)           │ │   │
│  │  └─────────────────────────────────────────────────────┘ │   │
│  │                                                            │   │
│  │  Volume Mount:                                            │   │
│  │  ┌─────────────────────────────────────────────────────┐ │   │
│  │  │ /var/lib/mysql                                      │ │   │
│  │  │ ↓ (mounted by)                                     │ │   │
│  │  │ PVC: mysql-data (1Gi storage)                     │ │   │
│  │  └─────────────────────────────────────────────────────┘ │   │
│  │                                                            │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘

          ↓ PVC Claims Storage From

┌─────────────────────────────────────────────────────────────────┐
│         Persistent Volume (PV)                                   │
│         Storage: 1Gi per replica                                 │
│         Access Mode: ReadWriteOnce                               │
└─────────────────────────────────────────────────────────────────┘
```

### **Linking Breakdown:**

#### **1. Secret → StatefulSet**
```yaml
env:
  - name: MYSQL_ROOT_PASSWORD
    valueFrom:
      secretKeyRef:
        name: mysql-secret        # ← References Secret resource
        key: mysqlrootpassword    # ← Uses specific key from Secret
```
- Pod reads password from Secret at startup
- Value: `cm9vdAo=` (base64 encoded "root")

#### **2. ConfigMap → StatefulSet**
```yaml
env:
  - name: MYSQL_DATABASE
    valueFrom:
      configMapKeyRef:
        name: mysql-config-map    # ← References ConfigMap resource
        key: mysqldatabasename    # ← Uses specific key from ConfigMap
```
- Pod reads database name from ConfigMap at startup
- Value: `devops`

#### **3. PVC → StatefulSet (Persistent Storage)**
```yaml
volumeMounts:
  - name: mysql-data
    mountPath: /var/lib/mysql    # ← Where data is mounted in pod

volumeClaimTemplates:
  - metadata:
      name: mysql-data           # ← PVC name (created automatically)
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 1Gi           # ← Storage size requested
```
- StatefulSet **automatically creates PVCs** for each replica
- Each pod gets its own dedicated storage
- Data persists even if pod restarts

---

## 📊 Persistent Volume Setup Explained

### **How PV/PVC Works in this Setup:**

#### **PVC Creation (Automatic)**
```bash
# StatefulSet creates 2 PVCs automatically
# Names: mysql-data-mysql-statefulset-0, mysql-data-mysql-statefulset-1
kubectl get pvc -n mysql
```

**Output:**
```
NAME                                   STATUS  VOLUME  CAPACITY  ACCESS MODES
mysql-data-mysql-statefulset-0         Bound   pvc-xxx  1Gi       RWO
mysql-data-mysql-statefulset-1         Bound   pvc-xxx  1Gi       RWO
```

#### **PV Creation (Automatic)**
```bash
# kind cluster creates local PVs automatically
kubectl get pv
```

#### **Pod to PVC to PV Mapping**
```
Pod: mysql-statefulset-0  →  PVC: mysql-data-mysql-statefulset-0  →  PV: pvc-xxx
Pod: mysql-statefulset-1  →  PVC: mysql-data-mysql-statefulset-1  →  PV: pvc-yyy
```

### **Key Features:**
- ✅ **Persistent**: Data survives pod crashes/restarts
- ✅ **Unique Storage**: Each pod replica gets separate storage
- ✅ **Ordered Deployment**: Pods deployed sequentially (pod-0, then pod-1)
- ✅ **Stable Network Identity**: DNS name `mysql-0.mysql-service`, `mysql-1.mysql-service`

---

## ✅ Verify Complete Setup

### **Check All Resources:**
```bash
# View all resources in mysql namespace
kubectl get all -n mysql

# Check detailed status
kubectl describe statefulset mysql-statefulset -n mysql
kubectl describe service mysql-service -n mysql

# View pod details with events
kubectl describe pod mysql-statefulset-0 -n mysql
```

### **Check Pod Logs:**
```bash
kubectl logs mysql-statefulset-0 -n mysql
kubectl logs mysql-statefulset-1 -n mysql
```

### **Access MySQL from Pod:**
```bash
kubectl exec -it mysql-statefulset-0 -n mysql -- bash
# Inside pod:
mysql -u root -p
# Enter password: root
SHOW DATABASES;
```

---

## 🧹 Cleanup

### **Delete All Resources:**
```bash
# Delete StatefulSet & Service
kubectl delete -f statefulset_and_service.yaml

# Delete ConfigMap
kubectl delete -f configmap.yaml

# Delete Secret
kubectl delete -f secret.yaml

# Delete Namespace (this deletes all resources in it)
kubectl delete -f namespace.yaml

# Delete the entire cluster
kind delete cluster --name mycluster
```

---

## 📝 Important Points to Remember

### **StatefulSet vs Deployment:**
| Feature | StatefulSet | Deployment |
|---------|------------|-----------|
| Pod Names | Stable (mysql-0, mysql-1) | Random |
| Storage | Can use PVCs | Ephemeral |
| Use Case | Databases, caching | Stateless apps |

### **Security Best Practices:**
- ⚠️ **Don't** store passwords in ConfigMaps
- ✅ **Always** use Secrets for sensitive data
- ⚠️ **Note**: base64 is NOT encryption, enable encryption at rest for production
- ✅ Use RBAC to limit Secret access

### **PV/PVC Concepts:**
- **PersistentVolume (PV)**: Cluster-level storage resource
- **PersistentVolumeClaim (PVC)**: Pod's storage request
- **volumeClaimTemplates**: Automatically creates PVCs for StatefulSet pods
- **accessModes**: `ReadWriteOnce` = only one pod can mount at a time

### **Configuration Hierarchy:**
1. **Secret** ← Most sensitive (passwords, tokens, keys)
2. **ConfigMap** ← Non-sensitive configuration
3. **StatefulSet** ← References both Secret & ConfigMap
4. **PVC** ← Requests storage from cluster
5. **PV** ← Actual storage provided by cluster

---

## 🔗 Useful Commands Reference

```bash
# Cluster management
kind get clusters                              # List all clusters
kind get nodes --name mycluster               # List nodes in cluster

# Namespace operations
kubectl get namespaces                        # List all namespaces
kubectl config set-context --current --namespace=mysql  # Switch namespace

# Resource inspection
kubectl get statefulsets -n mysql             # List StatefulSets
kubectl get pods -n mysql -o wide             # List pods with details
kubectl get pvc -n mysql                      # List PersistentVolumeClaims
kubectl get pv                                # List PersistentVolumes
kubectl get secrets -n mysql                  # List Secrets
kubectl get configmaps -n mysql               # List ConfigMaps

# Detailed information
kubectl describe pod <pod-name> -n mysql      # Full pod details
kubectl describe pvc <pvc-name> -n mysql      # Full PVC details

# Debugging
kubectl logs <pod-name> -n mysql              # View pod logs
kubectl exec -it <pod-name> -n mysql -- bash # Execute command in pod

# Deletion
kubectl delete pod <pod-name> -n mysql        # Delete specific pod (recreated by StatefulSet)
kubectl delete statefulset mysql-statefulset -n mysql  # Delete StatefulSet
```

---

## 📚 Additional Resources

- [Kubernetes StatefulSets Documentation](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Kubernetes Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Kubernetes ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [kind Documentation](https://kind.sigs.k8s.io/)

---

## 📧 Support

For issues or questions, refer to the YAML files in this repository or consult the Kubernetes official documentation.
