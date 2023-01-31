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

17.











