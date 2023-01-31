AWS Jenkins Kubernetes Integration

1. Install Ubuntu server on AWS for Jenkins server. # Free tire 
2. Configure security group to  custom TCP port 8080 anywhere.
3. Connect to the server through ssh. # Make sure you have your .pem file in the same folder
4. Jenkins need Java. So we install java first in the Jenkins server.
5. Sudo apt update # To update all the packages .
6. sudo apt install openjdk-8-jdk.

7. curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo tee \
    /usr/share/keyrings/jenkins-keyring.asc > /dev/null

8. echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
    https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
    /etc/apt/sources.list.d/jenkins.list > /dev/null

9.sudo apt-get update
  sudo apt-get install fontconfig openjdk-11-jre
  sudo apt-get install jenkins

10. systemctl status jenkins.

11. http://54.242.161.179:8080/ # copy the public ip of the jenkins server with port :8080 paste it in the browser.

12.Enter the password and configure the user and password for handy.

#Installing docker on ubuntu

13.sudo curl -fsSL get.docker.com | /bin/bash

# Add Jenkins server to docker machine to execute jenkins as user.
14. sudo usermod -aG docker jenkins
 
# Restart Jenkins 
15.sudo systemctl restart jenkins

# Installing  2 ubuntu seervers for master node and slave  node.

16. Install 2 ubuntu servers and configure security groups to Custom tcp to anywhere. 


Setup Kubernetes (K8s) Cluster on AWS
Create Ubuntu EC2 instance

install AWSCLI

 curl https://s3.amazonaws.com/aws-cli/awscli-bundle.zip -o awscli-bundle.zip
 
 apt install unzip python

 unzip awscli-bundle.zip
 
#sudo apt-get install unzip - if you dont have unzip in your system
 
./awscli-bundle/install -i /usr/local/aws -b /usr/local/bin/aws


## **Install kubectl on ubuntu instance**

 curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes- 
 release/release/stable.txt)/bin/linux/amd64/kubectl

 chmod +x ./kubectl
 
 sudo mv ./kubectl /usr/local/bin/kubectl
 
 kubectl  version




**### Install kops on ubuntu instance**

 curl -LO https://github.com/kubernetes/kops/releases/download/$(curl -s https://api.github.com/repos/kubernetes/kops/releases/latest | grep 
 tag_name | cut -d '"' -f 4)/kops-linux-amd64
 
 chmod +x kops-linux-amd64

 sudo mv kops-linux-amd64 /usr/local/bin/kops
 
**## Create an IAM user/role with Route53, EC2, IAM and S3 full access**

**## Attach IAM role to ubuntu instance**

# Note: If you create IAM user with programmatic access then provide Access keys. Otherwise region information is enough

aws configure



Create a Route53 private hosted zone (you can create Public hosted zone if you have a domain)

Routeh53 --> hosted zones --> created hosted zone  
Domain Name: valaxy.net
Type: Private hosted zone for Amzon VPC
create an S3 bucket

 aws s3 mb s3://demo.k8s.valaxy.net
Expose environment variable:

 export KOPS_STATE_STORE=s3://demo.k8s.valaxy.net
Create sshkeys before creating cluster

 ssh-keygen
Create kubernetes cluster definitions on S3 bucket

kops create cluster --cloud=aws --zones=ap-south-1b --name=demo.k8s.valaxy.net --dns-zone=valaxy.net --dns private 
Create kubernetes cluser

kops update cluster demo.k8s.valaxy.net --yes
Validate your cluster

 kops validate cluster
To list nodes

kubectl get nodes
To delete cluster

 kops delete cluster demo.k8s.valaxy.net --yes
Deploying Nginx pods on Kubernetes
Deploying Nginx Container

kubectl run sample-nginx --image=nginx --replicas=2 --port=80
# kubectl run simple-devops-project --image=yankils/simple-devops-image --replicas=2 --port=8080
kubectl get pods
kubectl get deployments
Expose the deployment as service. This will create an ELB in front of those 2 containers and allow us to publicly access them.

kubectl expose deployment sample-nginx --port=80 --type=LoadBalancer
# kubectl expose deployment simple-devops-project --port=8080 --type=LoadBalancer
kubectl get services -o wide






