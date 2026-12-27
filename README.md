# End-to-End AWS EKS Serverless Deployment with ALB Ingress & Kubernetes RBAC

<img width="1591" height="995" alt="image" src="https://github.com/user-attachments/assets/6293c81b-7a11-4091-9f5c-6d3d618db71d" />


---------------------------------------------------------------------------------------------------------------------------------------

## Architecture


<img width="1344" height="756" alt="image_8f95c3a0" src="https://github.com/user-attachments/assets/c7983f6f-68c2-46e9-a0a3-0914f06165a5" />





<img width="1104" height="566" alt="image" src="https://github.com/user-attachments/assets/d8c2f2ba-62f1-4d9f-8e91-fd04da4bad42" />





## Project Overview
This repository demonstrates an **end-to-end production-style deployment on Amazon EKS using AWS Fargate (serverless compute)**. The project covers provisioning an EKS cluster from scratch, configuring IAM OIDC and IRSA (IAM Roles for Service Accounts), deploying the **AWS Load Balancer Controller** via Helm to expose an application through an **AWS Application Load Balancer (ALB)**, troubleshooting container image/runtime issues, and enforcing **Zero-Trust Security using Namespace- and Cluster-level Kubernetes RBAC**.

---

## Architecture Flow
```text
Internet User
     │
     ▼ (HTTP Port 80)
AWS Application Load Balancer (ALB)  :policy/AWSLoadBalancerControllerIAMPolicy \
     --approve
   ```
3. Installed the **AWS Load Balancer Controller** using Helm:
   ```bash
   helm repo add eks https://github.io && helm repo update

   helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
     -n kube-system \
     --set clusterName=demo-cluster \
     --set serviceAccount.create=false \
     --set serviceAccount.name=aws-load-balancer-controller \
     --set region=ap-south-1 \
     --set vpcId=<VPC_ID>
   ```

### 3. Application Deployment & ALB Ingress Exposure
Applied the application manifests in the `game-2048` namespace and verified the provisioned AWS ALB endpoint:
```bash
kubectl apply -f manifests/deployment.yaml
kubectl apply -f manifests/service.yaml
kubectl apply -f manifests/ingress.yaml

kubectl get ingress -n game-2048
```

### 4. Zero-Trust Security with Kubernetes RBAC
Implemented least-privilege access control at two levels:

#### A. Namespace-Level RBAC (`Role` & `RoleBinding`)
Restricted the `dev-viewer` ServiceAccount to **read-only (`get`, `list`, `watch`)** operations on Pods strictly inside the `game-2048` namespace:
```bash
kubectl apply -f manifests/serviceaccount.yaml
kubectl apply -f manifests/role.yaml
kubectl apply -f manifests/rolebinding.yaml
```

#### B. Cluster-Level RBAC (`ClusterRole` & `ClusterRoleBinding`)
Extended visibility cluster-wide so `dev-viewer` can inspect Pods and Fargate Nodes across all namespaces while strictly blocking destructive actions (`delete`, `create`, `patch`):
```bash
kubectl apply -f manifests/clusterrole.yaml
kubectl apply -f manifests/clusterrolebinding.yaml
```

#### C. RBAC Verification Tests
```bash
# Allowed: List pods across all namespaces
kubectl get pods -A --as=system:serviceaccount:game-2048:dev-viewer

# Allowed: Inspect cluster nodes
kubectl get nodes --as=system:serviceaccount:game-2048:dev-viewer

# Denied (Forbidden): Attempt to delete pods
kubectl delete pods --all -n game-2048 --as=system:serviceaccount:game-2048:dev-viewer
```

---

## Real-World Troubleshooting Solved During Build
1. **Deprecated Registry Image (`ImagePullBackOff` / 404 Not Found):** The upstream sample manifest referenced an archived ECR Public image (`public.ecr.aws/l6m2t8p7/docker-2048:latest`). Resolved by updating the deployment to an active OCI-compliant image on AWS ECR Public (`public.ecr.aws/nginx/nginx:alpine`) and injecting the 2048 web application directly into the container web root.
2. **Docker v2 Schema 1 Incompatibility:** Identified and resolved `schema 1 image manifests are no longer supported` errors from containerd on Kubernetes `v1.31` by migrating to modern OCI-compliant images.
3. **Fargate Provisioning & Rollout Optimization:** Tuned replica counts during rollout so Fargate microVM provisioning completed reliably without stalling old ReplicaSets.

---

## Cleanup (Cost Management)
To avoid ongoing AWS charges for EKS Control Plane, Fargate compute, NAT Gateway, and ALB:
```bash
kubectl delete namespace game-2048
eksctl delete cluster --name demo-cluster --region ap-south-1
```
