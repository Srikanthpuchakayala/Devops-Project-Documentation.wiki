1. Create AWS EC2 instance

2. sudo apt update
    
3  sudo apt install openjdk-11-jre
    
4  java -version
   
5  curl -fsSL https://pkg.jenkins.io/debian/jenkins.io.key | sudo tee \   /usr/share/keyrings/jenkins-keyring.asc > /dev/null
    
6  echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \   https://pkg.jenkins.io/debian binary/ | sudo tee \   
    /etc/apt/sources.list.d/jenkins.list > /dev/null
    
7  sudo apt-get update 
    
8  sudo apt-get install jenkins
    
9  sudo systemctl enable jenkins
   
10  sudo systemctl start jenkins
   
11  sudo systemctl status jenkins
   
12  sudo cat /var/lib/jenkins/secrets/initialAdminPassword
   
13  history

14   sudo apt install docker.io
15   FROM node:12.2.0-alpine
16   WORKDIR app
17   COPY . .
18  RUN npm install
19  EXPOSE 8000
20  CMD ["node","app.js"]
21   docker build . -t node-app
22  sudo usermod -a -G docker $USER
23  docker run -d --name node-todo-app -p 8000:8000 todo-node-app
24   Got to jenkins job
25   Execute shell 
26   docker build . -t node-app-todo
27   docker run -d --name node-app-container -p 8000:8000 node-app-todo







    1  sudo apt update
    2  java -version
    3  curl -fsSL https://pkg.jenkins.io/debian/jenkins.io.key | sudo tee \   /usr/share/keyrings/jenkins-keyring.asc > /dev/null
    4  echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \   https://pkg.jenkins.io/debian binary/ | sudo tee \   /etc/apt/sources.list.d/jenkins.list > /dev/null
    5  sudo apt-get update
    6  sudo apt-get install jenkins
    7  sudo systemctl enable jenkins
    8  sudo systemctl start jenkins
    9  sudo systemctl status jenkins
   10  sudo cat /var/lib/jenkins/secrets/initialAdminPassword
   11  ssh-keygen
   12  cd .ssh
   13  dir
   14  cd ..
   15  ssh-keygen
   16  cd .ssh
   17  dir
   18  cat id_rsa
   19  cat id_rsa.pub 
       Add this public key in the git hub (Settings, SSh AND GPG Keys, Shh keys (NEw ssh key), tittle, (Authentication key), Public key from  terminal)

   20  cd ..
   21  cd  /var/lib/jenkins/workspace/node-todo-app
   22  dir
   23  sudo apt install nodejs
   24  sudo apt install npm
   25  clear
   26  sudo npm install
   27  node app.js
   28  history
   29  sudo rm Dockerfile
   30  sudo apt install docker.io
   31  vim Dockerfile
   32  sudo vim Dockerfile
   33  docker build . -t node-app-todo
   34  sudo usermod -a -G docker $USER
   35  Sudo reboot
   36  ssh again in to the system 
   37  cd /var/lib/jenkins/workspace/node-todo-app
   38   docker build . -t node-app-todo
    37  
   38 
   39  cd /var/lib/jenkins/
   40  docker build . -t node-app-todo
   41  docker run -d --name node-todo-app -p 8000:8000 todo-node-app
   42  docker run -d --name node-app-todo -p 8000:8000 node-app-todo
   43  docker ps
   44  history

  


