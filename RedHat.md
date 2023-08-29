# 安裝套件
RedHat使用`yum`來安裝套件  
``` sh
sudo yum install <Package-Name>
```

# Podman
## 命令 Commands
- 列出所有Images  
  ```
  podman image ls
  ```
- 列出所有Container
  ```
  podman ps -a
  ```
- 停止正在運行的Container
  ```
  podman stop <Container-ID/Container-Name>
  ```
- 刪除Container
  ```
  podman rm <Container-Name>
  ```
- 列出所有Pod (Pod類近Stack，可包含多個Container)
  ```
  podman pod list
  ```
- 刪除Pod
  ```
  podman pod rm <Pod-Name>
  ```
- 使用已知的Image來建立和啟動Container
  ```
  podman run <Image-Name> -e <Parameter-Name>='<Parameter-Value>' -e <Parameter-Name>='<Parameter-Value>'
  ```

## 使用YAML檔案同時建立多個Container 
使用YAML可以同時建立多個Container，會把這些Container放到同一個Pod中  
``` YAML
apiVersion: v1
kind: Pod
metadata:
  name: Form-Recognzier
spec:
  containers:
  - name: container-1
    image: container-image-1
    ports:
      - containerPort: 5000
        hostPort: 5000
        protocol: TCP
    env:
    - name: Parameter-1
      value: Value-1

```
使用命令`podman play kube <YAML-File-Name>`執行預先寫好的YAML檔案  
當你刪除由這個檔案建立的Pod時，其相關的Container也會用時刪除  

# 防火牆設定
設定Port Forwarding  
``` sh
sudo firewall-cmd --add-forward-port=port=<Port-Number>:proto=<Protocol>:toport=<To-Port-Number>
sudo firewall-cmd --add-forward-port=port=8080:proto=tcp:toport=8080
```
