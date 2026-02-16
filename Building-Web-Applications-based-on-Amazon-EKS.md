https://catalog.workshops.aws/eks-web-application/en-US/40-container/100-build-image

kubectl
[Install kubectl](https://catalog.workshops.aws/eks-web-application/en-US/30-setting/100-kubectl#install-kubectl)
kubectl is the CLI that commands a Kubernetes cluster.

Kubernetes uses Kubernetes API to perform actions related to creating, modifying, or deleting objects. When you use the kubectl CLI, the command invokes the Kubernetes API to perform the associated actions.

Click [here ](https://docs.aws.amazon.com/eks/latest/userguide/install-kubectl.html) to install the corresponding kubectl to the Amazon EKS version you want to deploy. In this workshop, we will install the latest kubectl binary(as of July 2025).

sudo curl -o /usr/local/bin/kubectl  \
   https://s3.us-west-2.amazonaws.com/amazon-eks/1.33.0/2025-05-01/bin/linux/amd64/kubectl

sudo chmod +x /usr/local/bin/kubectl

Use the command below to check that the latest kubectl is installed.

kubectl version --client=true

# Output Sample
Client Version: v1.33.0-eks-802817d
Kustomize Version: v5.6.0kubectl
[Install kubectl](https://catalog.workshops.aws/eks-web-application/en-US/30-setting/100-kubectl#install-kubectl)
kubectl is the CLI that commands a Kubernetes cluster.

Kubernetes uses Kubernetes API to perform actions related to creating, modifying, or deleting objects. When you use the kubectl CLI, the command invokes the Kubernetes API to perform the associated actions.

Click [here ](https://docs.aws.amazon.com/eks/latest/userguide/install-kubectl.html) to install the corresponding kubectl to the Amazon EKS version you want to deploy. In this workshop, we will install the latest kubectl binary(as of July 2025).

sudo curl -o /usr/local/bin/kubectl  \
   https://s3.us-west-2.amazonaws.com/amazon-eks/1.33.0/2025-05-01/bin/linux/amd64/kubectl

sudo chmod +x /usr/local/bin/kubectl

Use the command below to check that the latest kubectl is installed.

kubectl version --client=true

# Output Sample
Client Version: v1.33.0-eks-802817d
Kustomize Version: v5.6.0


Install eksctl
[Install eksctl](https://catalog.workshops.aws/eks-web-application/en-US/30-setting/200-eksctl#install-eksctl)
There are various ways to deploy an Amazon EKS cluster. AWS console, CloudFormation, CDK, eksctl, and Terraform are examples.

In this lab, we will deploy the cluster using eksctl.
eksctl

[eksctl ](https://eksctl.io/) is a CLI tool for easily creating and managing EKS clusters. It is written in Go language and deployed in CloudFormation form.

Download the latest eksctl binary using the command below.

curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp

Move the binary to the location /usr/local/bin.

sudo mv -v /tmp/eksctl /usr/local/bin

Use the command below to check the installation.

eksctl version

# Install Docker Solution (Amazon Linux 2 / Cloud9 EC2)
Step 1 — Install Docker
sudo yum update -y
sudo yum install docker -y

Step 2 — Start Docker Service
sudo service docker start


or (if systemctl is available):

sudo systemctl start docker

Step 3 — Enable Docker at Boot
sudo systemctl enable docker

Step 4 — Add ec2-user to Docker Group

Without this, you'll need sudo every time.

sudo usermod -aG docker ec2-user


Then log out and log back in (or run):

newgrp docker

Step 5 — Verify Installation
docker --version


You should see something like:

Docker version 24.x.x

# IAM Role for ECR from EC2

Option 1 — Attach an Inline Policy (Best Immediate Fix)

Inline policies do NOT count toward the 10 managed policy limit.

Steps:

Go to
IAM → Roles → EksWorkshopIdeRole

Click Add permissions

Choose Create inline policy

Select JSON

Paste:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecr:CreateRepository",
        "ecr:DescribeRepositories",
        "ecr:DeleteRepository",
        "ecr:GetAuthorizationToken",
        "ecr:BatchCheckLayerAvailability",
        "ecr:CompleteLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:InitiateLayerUpload",
        "ecr:PutImage",
        "ecr:BatchGetImage"
      ],
      "Resource": "*"
    }
  ]
}


Name it: ECRInlineAccess

Create policy.

Retry your ECR command — it should work immediately.

