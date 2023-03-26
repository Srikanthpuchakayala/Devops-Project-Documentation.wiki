This project works fine on AWS Amazon linux 2  free tier t2.micro 


* In this small project, we are going to containerize a web application through DOCKER by using JENKINS as the deployment tool. 
  
  So, in all we will need GIT, JENKINS and DOCKER. So, these are the following steps I drafted to help you go through this project.

* 1. Launch an EC2 instance for Docker host1. (I am using Amazon Linux ) 

  2. Install docker on EC2 instance and start services
  
  3.  ssh -i "key.pem" ec2-user@ec2-Public-IP.compute-1.amazonaws.com
  
  4. sudo su - (Change to root)
  
  5. yum install docker

  6. service docker status
  
  7. service docker start


  * create a new user for Docker management and add it to Docker (default) group
  
  8.  useradd dockervRam

  9. passwd dockervRam (applepen)

  10. usermod -aG docker dockervRam

*  Write a Docker file under /opt/docker
 
 11. mkdir /opt/docker 

 12. vi Dockerfile

# Pull base image

From tomcat:8-jre8

# Maintainer

MAINTAINER “vantech”

# copy war file on to container

COPY ./webapp.war /usr/local/tomcat/webapps

## open your dockerfile and follow the steps by simply coppyting and pasting into the docker file and save it :wq

13. cat Dockerfile

Login to Jenkins console and add Docker server to execute commands from Jenkins

Before doing so you need to download and install jenkins into your ec2-instance — for help see my previous projects or my github account for how to install and run jenkins. or easily download java and install jenkins.

Manage Jenkins → Configure system → Publish over SSH → add Docker server and credentials



**Downloading and installing Jenkins**

sudo yum update –y

sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo

sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key

amazon-linux-extras install epel 

amazon-linux-extras install java-openjdk11  

#on RedHat/CentOs 

#yum install epel-release # repository that provides 'daemonize'

#yum install java-11-openjdk-devel

#yum install jenkins

# Start jenkins serviceservice jenkins start

# Setup Jenkins to start at boot,

chkconfig jenkins on

Jenkins is Up and running 



Manage Jenkins → Configure system →(Add plugin first from manage plugins ) Publish over SSH → add Docker server and credentials
Username and password  Publish over SSH  (name:Docker_host,Hostname:Private IP,Username:dockervRam    (Tick the authentication) vi /etc/ssh/sshd_config

uncomment  password authentication (yes) and comment no)




** Create Jenkins job**


Repository : https://github.com/4vanessa/vantech.git

Branches to build : */main
