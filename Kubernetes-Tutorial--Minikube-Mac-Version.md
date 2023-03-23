https://minikube.sigs.k8s.io/docs/start/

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

vim nginx-deployment.yaml

kubectl apply -f nginx-deployment.yaml

kubectl get pod

kubectl get deployment

## **### delete with config**

kubectl delete -f nginx-deployment.yaml

## **\#Metrics**

kubectl top` The kubectl top command returns current CPU and memory usage for a cluster’s pods or nodes, or for a particular pod or node if specified.