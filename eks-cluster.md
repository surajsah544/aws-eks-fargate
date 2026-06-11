eksctl create cluster \
  --name demo-fargate-cluster \
  --region us-east-1 \
  --fargate

  This command will:

Create an EKS control plane
Create the required VPC networking resources
Configure AWS Fargate profiles for the default and kube-system namespaces
Update your kubeconfig automatically

⏱️ This process typically takes 15–20 minutes.