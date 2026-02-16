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

# Build Container Image

cat << EOF > Dockerfile
FROM nginx:latest
RUN  echo '<h1> test nginx web page </h1>'  >> index.html
RUN cp /index.html /usr/share/nginx/html
EOF

2	Create an image with the docker build command. In name, enter the name of the container image and in case of tag, if not named, you will have a value called latest. In this lab, you will write test-image by container image name. 
docker build -t test-image .   
1. Check the images created with the docker images command. 
docker images  
2. Run the image as a container with the docker run command. The command below uses a container image named test-image to run a container named test-nginx, which means that 8080 ports of the host and 80 ports of the container are mapped. 
docker run -p 8080:80 --name test-nginx test-image  
In other words, information passed to 8080 ports on the host is forwarded through the docker to 80 ports on the container.
You can use the docker ps command to check which containers are running on the current host. Open a new terminal and type the command below.
docker ps
You can check the status by outputting logs from the container with the docker logs command.

docker logs -f test-nginx

You can access into the inside shell environment of the container with docker exec command. After access, you can apprehend the internal structure and exit through the exit command.

docker exec -it test-nginx /bin/bash

Stop running containers with docker stop command.

docker stop test-nginx

If you type the docker ps command again, you can see that the container that was just running has disappeared from the list.

Delete the container with the docke rm command. The container deletion is possible only when the container is stopped.

docker rm test-nginx

Delete the container image with docke rmi command.

docker rmi test-image
￼