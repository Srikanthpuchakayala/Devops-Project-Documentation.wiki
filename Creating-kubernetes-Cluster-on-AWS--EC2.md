Part 1 Configuring Security Groups

Ports for the Control-plane (Master) Node(s)
1. TCP 6443      → For Kubernetes API server
2. TCP 2379–2380 → For etcd server client API
3. TCP 10250     → For Kubelet API
4. TCP 10259     → For kube-scheduler
5. TCP 10257     → For kube-controller-manager
6. TCP 22        → For remote access with ssh
7. UDP 8472      → Cluster-Wide Network Comm. — Flannel VXLAN


Ports for the Worker Node(s)
1. TCP 10250       → For Kubelet API
2. TCP 30000–32767 → NodePort Services†
3. TCP 22          → For remote access with ssh
4. UDP 8472        → Cluster-Wide Network Comm. — Flannel VXLAN

Create Security Group for Master
1. Go to the AWS Console, EC2 Service and choose Security Group from the left hand bar menu.

2. Click on create security group, name it `K8-Master-SG`and then click on `add inbound rule` to enter the ports described above. 
When you are done just click on create security group on the lower left of the page to finish the process.

3. Choose Security Group from the left hand bar menu one more time for the worker security group.

4. Click on create security group, name it `K8-Worker-SG`and then click on `add inbound rule` to enter the ports described above.
 When you are done just click on create security group on the lower left of the page to finish the process.


Part 2 Creating instances

1. Go to the AWS Console, EC2 Service and hit on `Launch instance`. t2 medium

2. Name your instance `kube-master` and choose Ubuntu 20.4 as AMI.

3. Choose `t2.medium`as instance type, choose your own key, select existing security groups and choose the master 
security group that we just created and finally hit on `launch instance`

4. Repeat the steps above to create the worker instance. Keep the same configuration and just name it `kube-worker-1`and choose the `K8-Worker-SG` security group.

5. Wait for the instances to boot up. Then ssh into both of them.

ssh -i “yourkey.pem” ubuntu@xxx.xxx.xx.xx ## (Replace x with your instance’s public IP address)


Part 3 Working with instances

1. First of all, we should change the hostnames of the instances so that we should know which one is master and which one is the worker.
 let’s start with the master node.

sudo hostnamectl set-hostname master

2. Then write `bash`and hit enter to see the new hostname.

3. Before installing Kubernetes packages, we should update the system.

sudo apt-get update

4. Now, we can install helper packages for Kubernetes.

sudo apt-get install -y apt-transport-https gnupg2

5. Continue installing the helper packages

curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
echo “deb https://apt.kubernetes.io/ kubernetes-xenial main” | sudo tee -a /etc/apt/sources.list.d/kubernetes.list


6. We need to update the system again after we are done with the helper packages.

sudo apt-get update

7. Continue with the Kubernetes installation including Docker

sudo apt-get install -y kubectl kubeadm kubelet kubernetes-cni docker.io






