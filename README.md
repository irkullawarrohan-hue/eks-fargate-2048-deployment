2048 Game Deployment on Amazon EKS using Fargate and AWS Load Balancer Controller

Production-style Kubernetes deployment of the classic 2048 game on Amazon EKS using a serverless Fargate architecture integrated with the AWS Load Balancer Controller, Application Load Balancer (ALB), IAM Roles for Service Accounts (IRSA), and Kubernetes Ingress resources.

This project demonstrates practical cloud engineering skills around:

Kubernetes on AWS (EKS)
Serverless container execution with Fargate
ALB-based ingress routing
IAM and OIDC integration
Helm deployments
Kubernetes networking
Infrastructure troubleshooting
Production-grade deployment workflows
Architecture
User Browser
      │
      ▼
AWS Application Load Balancer (ALB)
      │
      ▼
Kubernetes Ingress
      │
      ▼
Kubernetes Service
      │
      ▼
2048 Deployment Pods
      │
      ▼
Amazon EKS Cluster (Fargate)
Technologies Used
Technology	Purpose
Amazon EKS	Managed Kubernetes Cluster
AWS Fargate	Serverless pod execution
Kubernetes	Container orchestration
AWS Load Balancer Controller	Dynamic ALB provisioning
Application Load Balancer	External traffic routing
Helm	Kubernetes package management
IAM and OIDC	Secure Kubernetes-to-AWS authentication
kubectl	Kubernetes cluster management
eksctl	EKS cluster provisioning
Docker	Containerized application deployment
Features Implemented
Managed Kubernetes cluster on AWS
Serverless pod execution using Fargate
Dynamic ALB creation through Kubernetes Ingress
IAM Roles for Service Accounts (IRSA)
OIDC provider integration
Internet-facing ALB deployment
Kubernetes ingress-based routing
Real-world troubleshooting and debugging
Production-style cloud deployment workflow
Key Cloud Engineering Concepts Demonstrated
Amazon EKS Cluster Management

Created and managed an EKS cluster using eksctl.

Kubernetes Networking

Configured Services, Ingress resources, and external traffic routing.

AWS Fargate Integration

Executed Kubernetes workloads without EC2 worker nodes.

AWS IAM and Security

Configured:

IAM Policies
IAM Roles
OIDC Provider
IRSA Authentication
ALB Controller Deployment

Installed and configured the AWS Load Balancer Controller using Helm.

Infrastructure Troubleshooting

Resolved:

AWS region configuration issues
IAM and OIDC authentication setup issues
ALB controller deployment problems
Kubernetes ingress routing validation
Project Structure
.
├── README.md
├── manifests/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│
├── docs/
│   ├── cluster-creation.md
│   ├── fargate-profile.md
│   ├── oidc-setup.md
│   ├── irsa-setup.md
│   ├── alb-ingress.md
│   ├── application-verification.md
│
├── iam/
│   └── iam-policy.json
│
└── screenshots/
Deployment Workflow
1. Create EKS Cluster
eksctl create cluster \
--name demo-cluster \
--region us-east-1 \
--fargate
2. Configure kubectl
aws eks update-kubeconfig \
--name demo-cluster \
--region us-east-1
3. Create Fargate Profile
eksctl create fargateprofile \
--cluster demo-cluster \
--region us-east-1 \
--name alb-sample-app \
--namespace game-2048
4. Associate IAM OIDC Provider
eksctl utils associate-iam-oidc-provider \
--cluster demo-cluster \
--region us-east-1 \
--approve
5. Install AWS Load Balancer Controller
Add Helm Repository
helm repo add eks https://aws.github.io/eks-charts
Install Controller
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
-n kube-system \
--set clusterName=demo-cluster \
--set serviceAccount.create=false \
--set serviceAccount.name=aws-load-balancer-controller \
--set region=us-east-1 \
--set vpcId=<your-vpc-id>
6. Deploy Application
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml
7. Verify Ingress
kubectl get ingress -n game-2048
Deployment Proof
EKS Cluster Active

Fargate Profile Creation

IAM Service Account Setup

AWS Load Balancer Created

ALB Listener Rules

Kubernetes Ingress Output

Running 2048 Application

Skills Demonstrated
Kubernetes deployment workflows
Cloud-native networking
AWS infrastructure integration
Infrastructure troubleshooting
Kubernetes ingress architecture
IAM security configuration
DevOps deployment lifecycle
Container orchestration
Relevance

This project demonstrates how cloud-native applications are deployed using:

Managed Kubernetes
Serverless compute
Dynamic load balancing
Secure IAM authentication
Infrastructure automation
Kubernetes-native traffic routing

Relevant for:

Cloud Engineer roles
DevOps Engineer roles
Platform Engineer roles
Site Reliability Engineer roles
Kubernetes Administrator roles

Author
Rohan Irkullawar