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
       sudo apt install openjdk-11-jre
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




# Editing Live DevOps Project for Resume Jenkins CICD with GitHub Integration (Notes)

    1  sudo apt update
       sudo apt install openjdk-11-jre
    
    2  java -version
    
    3  curl -fsSL https://pkg.jenkins.io/debian/jenkins.io.key | sudo tee \   /usr/share/keyrings/jenkins-keyring.asc > /dev/null
    
    4  echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \   https://pkg.jenkins.io/debian binary/ | sudo tee \   
       /etc/apt/sources.list.d/jenkins.list > /dev/null
    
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
   
   35  docker build . -t node-app-todo
   
   36  history
   
   37  sudo reboot
   
   38  cd
   
   39  cd /var/lib/jenkins/workspace/node-todo-app
   
   40  docker build . -t node-app-todo
   
   41  docker run -d --name node-todo-app -p 8000:8000 todo-node-app
   
   42  docker run -d --name node-app-todo -p 8000:8000 node-app-todo
   
   43  docker ps
   
   44  history
   
   45  docker ps
   
   46  sudo docker kill ab571106cc25
   
   47  docker ps
   
   48  Go to jenkins job (Project node-todo-app)
   
   49  Execute shell (Inside)
   
   50  docker build . -t node-app-todo
   
   51  docker run -d --name node-app-todo -p 8000:8000 node-app-todo
   
   52  sudo chmod 777 /var/lib/jenkins/workspace/node-todo-app
  
   53   sudo usermod -a -G docker jenkins
  
   54   sudo systemctl restart jenkins
  
   55 # build the job again.
  
   For Automate
  
   56 docker ps 
  
   57  sudo docker kill c1d32f8c2b59 
  
   58 sudo docker rm  c1d32f8c2b59 
   
   59  Goto Dashboard ,[Manage Jenkins],[Plugin Manager]
  
   60  look for GitHub Integration
   
   61  go to github and look for webhook , new ( https://github.com/Srikanthpuchakayala/node-todo-cicd/settings/hooks/new)
  
   62 Payload URL: add the jenkins url with (github-webhook) extension ((Payload URL:http://34.205.142.17:8080/github-webhook/)
  
   63 Content type:application/json
   
   64  Which events would you like to trigger this webhook?:  Just the push event.
  
   65 add the tick (Active).
  
   66  add the webhook.
  
   67  go to jenkins jo and configure, Build Triggers, GitHub hook trigger for GITScm polling  (Select) Save and apply.
  
   68  change the code in the source code (Srikanthpuchakayala/node-todo-cicd/views/todo.ejs)



