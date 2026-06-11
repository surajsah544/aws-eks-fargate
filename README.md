# 🚀 Deploying 2048 Game on Amazon EKS using AWS Fargate

## 📌 Project Overview

This project demonstrates how to deploy a containerized application on **Amazon Elastic Kubernetes Service (EKS)** using **AWS Fargate** without managing EC2 worker nodes. The application is exposed to the internet using the **AWS Load Balancer Controller**, which automatically provisions an **Application Load Balancer (ALB)** based on Kubernetes Ingress resources.

The sample application used in this project is the popular **2048 Game**.

---

## 🏗️ Architecture

```
Internet Users
       │
       ▼
Application Load Balancer (ALB)
       │
       ▼
Kubernetes Ingress
       │
       ▼
2048 Service (ClusterIP)
       │
       ▼
2048 Pods running on AWS Fargate
       │
       ▼
Amazon EKS Control Plane
```

---

## 🛠️ Technologies Used

* Amazon EKS
* AWS Fargate
* AWS CLI
* kubectl
* eksctl
* Helm
* AWS Load Balancer Controller
* Kubernetes Ingress
* IAM Roles for Service Accounts (IRSA)

---

## 📋 Prerequisites

Before starting, ensure you have:

* AWS Account
* IAM User with administrative permissions
* Ubuntu EC2 Instance
* AWS CLI installed and configured
* kubectl installed
* eksctl installed
* Helm installed

---

## 🚀 Deployment Steps

### 1. Create EKS Cluster with Fargate

```bash
eksctl create cluster \
  --name demo-fargate-cluster \
  --region us-east-1 \
  --fargate
```

---

### 2. Create Fargate Profile

```bash
eksctl create fargateprofile \
  --cluster demo-fargate-cluster \
  --region us-east-1 \
  --name alb-sample-app \
  --namespace game-2048
```

---

### 3. Associate IAM OIDC Provider

```bash
eksctl utils associate-iam-oidc-provider \
  --cluster demo-fargate-cluster \
  --region us-east-1 \
  --approve
```

---

### 4. Install AWS Load Balancer Controller

Download IAM Policy:

```bash
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/main/docs/install/iam_policy.json
```

Create IAM Policy:

```bash
aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy.json
```

Create IAM Service Account:

```bash
eksctl create iamserviceaccount \
  --cluster=demo-fargate-cluster \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --role-name AmazonEKSLoadBalancerControllerRole \
  --attach-policy-arn=arn:aws:iam::<ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve \
  --region=us-east-1
```

Install Controller using Helm:

```bash
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=demo-fargate-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=us-east-1 \
  --set vpcId=<VPC_ID>
```

---

### 5. Deploy the 2048 Application

Create Namespace:

```bash
kubectl create namespace game-2048
```

Deploy Application:

```bash
kubectl apply -n game-2048 -f https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/main/docs/examples/2048/2048_full.yaml
```

---

### 6. Verify Deployment

Check Pods:

```bash
kubectl get pods -n game-2048
```

Check Ingress:

```bash
kubectl get ingress -n game-2048
```

Expected Output:

```text
NAME           CLASS   HOSTS   ADDRESS                                        PORTS
ingress-2048   alb     *       k8s-game2048-xxxx.us-east-1.elb.amazonaws.com  80
```

---

## 📊 Validation

* Verified AWS Load Balancer Controller deployment.
* Confirmed Fargate pods were in the `Running` state.
* Validated healthy targets in the ALB Target Group.
* Successfully accessed the application through the ALB DNS endpoint.

---

## 🧹 Cleanup

Delete the EKS cluster and associated resources:

```bash
eksctl delete cluster \
  --name demo-fargate-cluster \
  --region us-east-1
```

---

## 🎯 Key Learnings

* Provisioning Amazon EKS clusters using eksctl.
* Running Kubernetes workloads on AWS Fargate.
* Configuring IAM Roles for Service Accounts (IRSA).
* Deploying and managing the AWS Load Balancer Controller.
* Exposing applications using Kubernetes Ingress and AWS ALB.
* Troubleshooting IAM permissions and ALB target health issues.

---

## 👨‍💻 Author

**Suraj Sah**

If you found this project useful, feel free to ⭐ the repository and connect with me on LinkedIn.
