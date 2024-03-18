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

## Minikube Reference
[GitHub - Minikube](https://github.com/kubernetes/minikube)  
[minikube start](https://minikube.sigs.k8s.io/docs/start/)  
[Configuration](https://minikube.sigs.k8s.io/docs/handbook/config/)  
[[Day 2] Minikube 安裝與配置](https://ithelp.ithome.com.tw/articles/10192490)  
[[Day 5] 在 Minikube 上跑起你的 Docker Containers - Pod & kubectl 常用指令](https://ithelp.ithome.com.tw/articles/10193232)  
[Kubectl](https://minikube.sigs.k8s.io/docs/handbook/kubectl/)  

# Azure Kubernetes Service
- Allow to transfer and deploy Kubernetes collection services on Azure  
- Allow to integrate with Azure AD in order to use Kubernetes RBAC (Access control) and monitor health of resources

# Related - Docker
Check [Docker](https://github.com/chanandrew96/MyLearning/wiki/Docker) for more information about how Kubernetes work with Docker

# Reference
[Kubernetes 基礎教學（一）原理介紹](https://cwhu.medium.com/kubernetes-basic-concept-tutorial-e033e3504ec0)  
[What is Azure Kubernetes Service?](https://learn.microsoft.com/en-us/azure/aks/intro-kubernetes)  
[Using kubectl to Create a Deployment](https://kubernetes.io/docs/tutorials/kubernetes-basics/deploy-app/deploy-intro/)  
[GitHub - Kubernetes](https://github.com/kubernetes/kubernetes)  
[学习 Kubernetes 基础知识](https://kubernetes.io/zh-cn/docs/tutorials/kubernetes-basics/)  
[Kubernetes 基礎教學（一）原理介紹](https://chengweihu.com/kubernetes-tutorial-1-pod-node/)  
[Install Tools](https://kubernetes.io/docs/tasks/tools/)  
[Install and Set Up kubectl on Windows](https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/)  
[了解及編寫 Kubernetes 的 yaml](https://javatoybox.blogspot.com/2019/01/kubernetes-yaml.html)  
