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