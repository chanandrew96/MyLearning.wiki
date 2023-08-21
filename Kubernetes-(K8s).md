# Introduction
Kubernetes is a open-source system used to maintenance microservices, and allow to automating deployment, scalling & management of multi-container on multi-device

# kubectl
## Installation
1. Use `curl` to download the kubectl.exe
``` shell
curl.exe -LO "https://dl.k8s.io/release/v1.28.0/bin/windows/amd64/kubectl.exe"
```
2. Add the `kubectl.exe` to the PATH
3. Verify `kubectl` ready
``` shell
kubectl version
```

# Minikube
- Not supporting HA (High Availability)
- Will create VM on host machine & create signle-node Kubernetes Cluster
## Installation
1. Download the installation package according to your OS from [Minikube](https://minikube.sigs.k8s.io/docs/start/)  

# Azure Kubernetes Service
- Allow to transfer and deploy Kubernetes collection services on Azure  
- Allow to integrate with Azure AD in order to use Kubernetes RBAC (Access control) and monitor health of resources

# Related - Docker
Check [Docker](https://github.com/chanandrew96/MyLearning/wiki/Docker) for more information about how Kubernetes work with Docker

# Reference
[Kubernetes 基礎教學（一）原理介紹](https://cwhu.medium.com/kubernetes-basic-concept-tutorial-e033e3504ec0)  
[What is Azure Kubernetes Service?](https://learn.microsoft.com/en-us/azure/aks/intro-kubernetes)  

