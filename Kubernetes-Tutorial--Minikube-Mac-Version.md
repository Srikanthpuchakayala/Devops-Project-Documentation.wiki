https://minikube.sigs.k8s.io/docs/start/

https://gitlab.com/nanuchi/youtube-tutorial-series

https://kubernetes.io/docs/tasks/tools/

https://gitlab.com/nanuchi/youtube-tutorial-series/-/blob/master/basic-kubectl-commands/cli-commands.md

https://gitlab.com/nanuchi/youtube-tutorial-series/-/tree/master/kubernetes-configuration-file-explained

https://github.com/ahmetb/kubectx#installation

https://gitlab.com/nanuchi/youtube-tutorial-series/-/blob/master/kubernetes-ingress/dashboard-ingress.yaml

https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/

https://kubernetes.github.io/ingress-nginx/deploy/baremetal/

https://artifacthub.io/

https://github.com/helm/charts

https://helm.sh/docs/intro/install/

https://gitlab.com/nanuchi/youtube-tutorial-series/-/tree/master/kubernetes-volumes


## **install hyperkit and minikube**

brew update

brew install hyperkit

brew install minikube

kubectl

minikube

******## create minikube cluster******

minikube start --vm-driver=hyperkit

kubectl get nodes

minikube status

kubectl version

kubectl get nodes

kubectl get pods

kubectl get services

kubectl create deployment nginx-depl --image=nginx

kubectl get deployment 

kubectl get pods

kubectl get replicaset

kubectl edit deployment nginx-depl
## edit the nginx Spec: containers: _images: nginx:1.16 ##

kubectl get pods


## **Debugging Pods **

kubectl logs (container name and Id) nginx


kubectl create deployment mongo-depl --image=mongo

kubectl get pods 
kubectl logs  mongo-depl-(container name and Id)
kubectl describe pod (pod-name) : mongo 

kubectl get pods 

kubectl exec -it (pod name): mongo --bin/bash 

ls 

exit 

kubectl get deployment 

kubectl get pods 

kubectl delete deployment (deployment name ):mongo-depl

kubectl get pods

kubectl delete deployment (deployment name ):nginx 


**## ## **### delete cluster and restart in debug mode****

minikube delete

minikube start --vm-driver=hyperkit --v=7 --alsologtostderr

minikube status

## **### kubectl commands**

kubectl get nodes

kubectl get pod

kubectl get services

kubectl create deployment nginx-depl --image=nginx

kubectl get deployment

kubectl get replicaset

kubectl edit deployment nginx-depl

## **### debugging**

kubectl logs {pod-name}

kubectl exec -it {pod-name} -- bin/bash

## # **### create mongo deployment**

kubectl create deployment mongo-depl --image=mongo

kubectl logs mongo-depl-{pod-name}

kubectl describe pod mongo-depl-{pod-name}

## **### delete deplyoment**

kubectl delete deployment mongo-depl

kubectl delete deployment nginx-depl

## **### create or edit config file**

touch nginx-deployment.yaml

vim nginx-deployment.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.16
        ports:
        - containerPort: 8080


kubectl apply -f nginx-deployment.yaml

touch nginx-service.yaml

vim nginx-service.yaml

apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080

kubectl apply -f nginx-service.yaml

kubectl get service 

kubectl describe service nginx-service (Service name )


kubectl get pod

kubectl get deployment nginx-deployment -o yaml > nginx-deployment-result.yaml

## **### delete with config**

kubectl delete -f nginx-deployment.yaml

kubectl delete -f nginx-service.yaml

## **\#Metrics**

kubectl top` The kubectl top command returns current CPU and memory usage for a cluster’s pods or nodes, or for a particular pod or node if specified.




## **Demo Project with mango db and mongo express**

We have already created a cluster with minikube, Lets check it.


Kubectl get all

## For now we have default kubernetes service 

https://gitlab.com/nanuchi/youtube-tutorial-series/-/tree/master/demo-kubernetes-components (Deployment fills link )


touch mongo.yaml
vim mongo.yaml


apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongodb-deployment
  labels:
    app: mongodb
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongodb
  template:
    metadata:
      labels:
        app: mongodb
    spec:
      containers:
      - name: mongodb
        image: mongo
        ports:
        - containerPort: 27017
        env:
        - name: MONGO_INITDB_ROOT_USERNAME
          valueFrom:
            secretKeyRef:
              name: mongodb-secret
              key: mongo-root-username
        - name: MONGO_INITDB_ROOT_PASSWORD
          valueFrom: 
            secretKeyRef:
              name: mongodb-secret
              key: mongo-root-password
---
apiVersion: v1
kind: Service
metadata:
  name: mongodb-service
spec:
  selector:
    app: mongodb
  ports:
    - protocol: TCP
      port: 27017
      targetPort: 27017

=========================================================

just in case we got error 
(echo -n 'username'  | base64 ===== it will generate  "dXNlcm5hbWU" check if it is same or not )
echo -n 'password' | base64 ======= cGFzc3dvcmQ  ) 



touch mongo-secret.yaml
vim mongo-secret.yaml

apiVersion: v1
kind: Secret
metadata:
    name: mongodb-secret
type: Opaque
data:
    mongo-root-username: dXNlcm5hbWU=
    mongo-root-password: cGFzc3dvcmQ=
======================================================

change directory to C:\Users\chinna\Desktop\Udemy\KUBERNETES\Kubernates with minikube  project  deployment files\demo-kubernetes-components


cd demo-kubernetes-components

ls  #(mongo-secret.yamal and mongo.yaml should be present )

kubectl apply -f mongo-secret.yaml

kubectl get secret

kubectl apply -f mongo.yaml

kubectl get pods 

kubectl get pods --watch 

kubectl describe pod (pod name): mongodb-deployment-78444d94d6...


kubectl get pod 

now we are gonna create a service. but in our case we have already  created in mongo.yaml file.

kubectl get service 

kubectl get pod -o wide

kubectl get all 

=====================================================


### now we are creating a  mongo express 

touch mongo-express.yaml
vim mongo-express.yaml


apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongo-express
  labels:
    app: mongo-express
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongo-express
  template:
    metadata:
      labels:
        app: mongo-express
    spec:
      containers:
      - name: mongo-express
        image: mongo-express
        ports:
        - containerPort: 8081
        env:
        - name: ME_CONFIG_MONGODB_ADMINUSERNAME
          valueFrom:
            secretKeyRef:
              name: mongodb-secret
              key: mongo-root-username
        - name: ME_CONFIG_MONGODB_ADMINPASSWORD
          valueFrom: 
            secretKeyRef:
              name: mongodb-secret
              key: mongo-root-password
        - name: ME_CONFIG_MONGODB_SERVER
          valueFrom: 
            configMapKeyRef:
              name: mongodb-configmap
              key: database_url
---
apiVersion: v1
kind: Service
metadata:
  name: mongo-express-service
spec:
  selector:
    app: mongo-express
  type: LoadBalancer  
  ports:
    - protocol: TCP
      port: 8081
      targetPort: 8081
      nodePort: 30000
======================================================

## creating mongo configmap.yaml file  

touch mongo-configmap.yaml
vim mongo-configmap.yaml

apiVersion: v1
kind: ConfigMap
metadata:
  name: mongodb-configmap
data:
  database_url: mongodb-service

============================================================

## **kubectl apply commands in order**

kubectl apply -f mongo-secret.yaml
kubectl apply -f mongo.yaml
kubectl apply -f mongo-configmap.yaml 
kubectl apply -f mongo-express.yaml
kubectl get service      ---(It should show loadbalancer type)

minikube service mongo-express-service(Service name)

execute the above command, it should open the browser with mongo express

In the web browser create a test database it should reflect on cluster

====================================================
kubectl cluster-info
kubectl create namespace my-namespace
kubectl get namespace 


brew install kubectx
kubens
kubens my-namespace

kubectx installation for mac linux windows (https://github.com/ahmetb/kubectx/blob/master/kubectx)

## **kubectl get commands**

kubectl get pod
kubectl get pod --watch
kubectl get pod -o wide
kubectl get service
kubectl get secret
kubectl get all | grep mongodb

## kubectl debugging commands****

```
kubectl describe pod mongodb-deployment-xxxxxx
kubectl describe service mongodb-service
kubectl logs mongo-express-xxxxxx
```


## **give a URL to external service in minikube**

minikube service mongo-express-service



=====================================================

Ingress 