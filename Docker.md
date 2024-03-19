![Docker](https://www.freecodecamp.org/news/content/images/size/w1000/2021/11/docker-illustration-2.png)

# Installation
- Docker Hub / Docker Windows  
To start using Docker, you must install the Docker first  
You could find the installer on [Docker offical website](https://www.docker.com/)  
- WSL (WSL2)  
Install WSL2 Linux Core Update Patch from [Microsoft](https://learn.microsoft.com/zh-tw/windows/wsl/install-manual#step-4---download-the-linux-kernel-update-package)  
[Download MSI Installer](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)  
Or you can execute command `wsl --update` to install the WSL

## Run Docker in WSL without Docker Desktop
[Run Docker in WSL Without Docker Desktop](https://linuxhint.com/run-docker-in-wsl-without-docker-desktop/)  
Install docker in WSL using command `sudo apt install docker.io -y`, then you can execute the docker command  

# Docker Container
- Include dependency, code

# Docker Image
- Dockerfile that specific how the application run

## Choose your Python Image on Docker Hub
[Docker Hub - Python Image](https://hub.docker.com/_/python)  

# Build Docker Image
- Using Command Line  
  Execute `docker build --tag [YOUR TAG FOR THE IMAGE]`  
- Visual Studio Code  
  Install the Docker extension  
Then, right-click on the Dockerfile and select "Build Image..." option  
![image](https://user-images.githubusercontent.com/12830221/237058375-e26008a3-6c3d-4ac0-9e5a-422d71a9de15.png)  
Insert the Image Tag, and the build will be started  
![image](https://user-images.githubusercontent.com/12830221/237058537-1cab1e83-4b03-4d34-a242-ff754ec08dbf.png)  

# Run Image
Execute the command `docker images` to show all available images  
Then execute command `docker run` or `docker run [IMAGE_NAME]` to run the image  
Options:  
- `-d`: Run in detached mode
- `-p`: Specify the port to be exposed
## Allow container to access NVIDIA GPU
To allow docker container to use NVIDIA GPU, you can add `--gpus [GPU SELECTION]` in the `run` command  
``` console
# Allow access to all GPUs
docker run -it --rm --gpus all [IMAGE_NAME]
# Specific GPU by ID
docker run -it --rm --gpus device=GPU-3a23c669-1f69-c64e-cf85-44e9b07e7a2a [IMAGE_NAME]
# Specific GPU by GPU order (Below selected first and third GPUs)
docker run -it --rm --gpus '"device=0,2"' [IMAGE_NAME]
```

# Docker Command
`docker login -u "[USER_NAME]" -p "[PASSWORD]" docker.io`  
Login to docker  
`docker images`  
Show all docker images  
`docker ps`  
Shows all running containers  
`docker stop [CONTAINER_NAME]`  
Stop the specific container  
`docker container prune`  
Remove unused resources to free up space  
`docker tag [SOURCE_IMAGE_NAME]:[TAG_NAME] [USER_NAME]/[DEST_IMAGE_NAME]:[TAG_NAME]`  
Create tag for the image (Remember to include your username for you to push the image)  
`docker push [USER_NAME]/[IMAGE_NAME]:[TAG_NAME]`  
Push your docker image to hub (You need to tag the image before push)  

# Change docker build location on Windows
Go to folder `%USERPROFILE%\.docker` and create/open `daemon.json` file  
Add below json content into the file  
``` Json
{
  # Version before v17.05.0
  "graph": "/path/to/your/new/docker/root",
  # Version v17.05.0 or newer
  "data-root": "/path/to/your/new/docker/root",
  "experimental": false,
}
```  
Then, restart the Docker service  
You could execute PowerShell command for the restart 
```PowerShell
Restart-Service Docker
```

# Change Docker Data Root on command line  
Locate and add dockerd folder to your PATH parameter  
The dockerd should locate at `C:\Program Files\Docker\Docker\resources` by default  
``` Console
# Stop your service:
sc stop docker

# Unregister your dockerd service:
dockerd --unregister-service

# Then re-register your service with the new data-file path:
# Remember don't access to dockerd folder in your command line, or it will failed to execute the command
dockerd --register-service --data-root e:\ProgramData\docker

# Then start your service
sc start docker
```

# Swap Memory
Before moving to setting Memory limit in Docker, here are some concept about Swap Memory  
If running out of physical memory (RAM), virtual memory can be used, which will store data in memory on disk  
However, reading from disk will slows down the performance  

# CPU & Memory limit in Docker
It is important to set the memory limit for each container, since OOME (Out Of Memory Exception) will be throw and starts killing any processes (Include docker & system process)  
It turns out may caused docker or system process killed  
## Memory
We can set memory limit that container can use (Maximum of memory)  
The minumum allowed value is 6m (6MB)  
In below sample command, we limited the nginx container only allow to use 512MB memory  
`docker run -m 512m nginx`  
If `--memory-swap` is not set, the container is allowed to use 2 times of the memory set in `-m`/`--memory`. In above sample, the nginx container will allowed to use in total 1024MB memory and swap  
By setting a higher value in `--memory-swap` allow container to use (swap - memory) swap memory  
To prevent container use memory swap, set `--memory-swap` with same value set in `--memory`  
Setting swap memory can help to decrease the chances from throwing OOME  
Or, we can set reservation for each container (Minimum of memory), it will works when the host machine detected with contention or low memory  
In below sample command, we set 256MB memory reserved for nginx and 512MB memory for maximun  
`docker run -m 512m --memory-reservation=256m nginx`  
### References
[Docker Container Memory Limits Explained](https://www.thorsten-hans.com/limit-memory-for-docker-containers/)  
![Swap Memory](https://www.thorsten-hans.com/limit-memory-for-docker-containers/images/docker-memory-2.png)  
## CPU
We can set CPUs limit (Maximum of CPUs)  
In below sample command, we limit 2 CPUs allowed for container to use  
`docker run --cpus=2 nginx`  
Or, we can set the priority for container  
Defaul each container with 1024, higher number with higher priority  
`docker run --cpus=2 --cpu-shares=2000 nginx`  
## Docker-compose file setting (CPUs & Memory)  
For detail, you can reference to [Baeldung tutorial](https://www.baeldung.com/ops/docker-memory-limit#compose)  
```
services:
  service:
    image: nginx
    deploy:
        resources:
            limits:
              cpus: 0.50
              memory: 512M
            reservations:
              cpus: 0.25
              memory: 128M
```
## Verify the setting
We can verify the limit we set by command `docker stats`  

# MSSQL in Docker  
[Docker Hub - MSSQL](https://docs.docker.com/samples/ms-sql/)  
[awesome-compose](https://github.com/docker/awesome-compose)  
The MSSQL docker image is using Ubuntu, you may select and install the related Ubuntu OS in order to process  
(Check the "Full Tag Listing" on [Docker Hub](https://hub.docker.com/_/microsoft-mssql-server) for the Ubuntu Version you need)  

## Restore database backup file into the container
[Microsoft Learn - Copy and Restore database backup file into the container](https://learn.microsoft.com/en-us/sql/linux/tutorial-restore-backup-in-sql-server-container?view=sql-server-ver16#copy-a-backup-file-into-the-container)  
1. Copy the database backup image into the container and place to the Database Backup folder  
2. Use sqlcmd command to restore the backup file to the container  

### Sample Dockerfile to restore the database (SQL Server)
```Dockerfile
# Base image 
FROM mcr.microsoft.com/mssql/server:2019-GA-ubuntu-16.04

# Use SQL Server Express Edition
ENV ACCEPT_EULA=Y MSSQL_PID=Express

# Enable SA account 
ENV ACCEPT_EULA=Y
ENV SA_PASSWORD=YourStrong@Passw0rd

# Copy backup file from Windows mount location
COPY ./[DATABASE].bak /var/opt/mssql/backup/

# Restore database 
RUN /opt/mssql/bin/sqlservr & sleep 30 && /opt/mssql-tools/bin/sqlcmd -S localhost -U SA -P $SA_PASSWORD -Q "RESTORE DATABASE [DATABASE]FROM DISK='/var/opt/mssql/backup/[DATABASE].bak' WITH MOVE '[DATABASE]' TO '/var/opt/mssql/data/[DATABASE].mdf', MOVE '[DATABASE]_log' TO '/var/opt/mssql/data/[DATABASE].ldf'"  

# Expose port 1433 
EXPOSE 1433

# Run SQL Server
CMD ["/opt/mssql/bin/sqlservr"]
```

# Flask + Docker
[實作 Dockerfile + flask 教學 (附GitHub完整程式)](https://www.maxlist.xyz/2020/01/11/docker-flask/)  

# Dockerize .Net Framework 4.x Application
Below sample based on .Net Framework 4.7.2 and reference from [Running a simple ASP.NET 4.7.2 Framework Web application on Docker](https://github.com/ovishesh/Docker-NET472#running-a-simple-aspnet-472-framework-web-application-on-docker)  
1. Create dockerfile
``` dockerfile
FROM microsoft/dotnet-framework:4.7.2-sdk-windowsservercore-1803 AS build
WORKDIR /app

# copy csproj and restore as distinct layers
COPY *.sln .
COPY <path-to>/*.csproj ./<path-to>/
COPY <path-to>/*.config ./<path-to>/
RUN nuget restore

# copy everything else and build app
COPY <path-to>/. ./<path-to>/
WORKDIR /app/<path-to>
RUN msbuild /p:Configuration=Release

FROM microsoft/aspnet:4.7.2-windowsservercore-1803 AS runtime
WORKDIR /inetpub/wwwroot
COPY --from=build /app/<path-to>/. ./
```
2. Run docker build & run command  

# Docker Compose
Docker Compose allowed us to start and connect multiple container  
We can start multiple container, which marked in the `yaml` file by using the command `docker compose up`  
Or we can stop all container in `yaml` file by `docker compose down`, even delete all related container by `docker compose rm`  
You can use Docker Compose file to pack multiple application together  
[Reference for the docker-compose-file](https://learn.microsoft.com/zh-tw/visualstudio/docker/tutorials/tutorial-multi-container-app-mysql#create-a-docker-compose-file)  
## Sample Docker Compose file (`yaml` file)
Using the `yaml` file below will build current folder for web application and host on port 8000 (mapping with default port 5000 for Flask application), also start redis using the image `redis:alpine`  
``` yaml
version: '2'
services:
  web:
    build: .
    ports:
      - "8000:5000:
    redis:
      image: "redis:alpine"
```
The sample above copied from [Docker Docs](https://docs.docker.com/compose/gettingstarted/)  

## Start Container by `yaml` file
Execute command with specific `yaml` file  
``` sh
docker compose -f <yaml-file> up
docker compose -f <yaml-file> down
```

## Docker Compose Reference
[Docker 學習筆記 docker-compose.yml](https://jessie75919.medium.com/docker-%E5%AD%B8%E7%BF%92%E7%AD%86%E8%A8%98-docker-compose-yml-968eb83743c6)  
[Docker — 从入门到实践 - 使用 compose 文件](https://yeasy.gitbook.io/docker_practice/swarm_mode/stack)  

# Docker Stack
If you are using Docker Swarm, you may use Docker Stack besides from Docker-compose (`docker stack deploy`)  
Using Docker Stack can set the number of instances and replicas for the containers  
Since `build` command is not supported in Docker Stack (the `build` in `yaml` file cannot be processed using Docker Stack), `docker build` is needed for building the image before passing into Docker Stack. And update the `yaml` file to include the image `image: <image-name>`  
[Reference for converting the yaml file from Docker Compose to Docker Stack](https://www.libe.net/en-docker-swarm)  

# Nerdctl
[Nerdctl](https://github.com/containerd/nerdctl) is a docker-compatible CLI for containerd  
Support docker command  

# Azure Container Instances
Azure allow user to run Docker container on-demand in a managed and serverless environment  

# Related - Kubernetes
Check [Kubernetes](https://github.com/chanandrew96/MyLearning/wiki/Kubernetes-(K8s)) for more information about how to work Kubernetes with Docker

# Troubleshoot
## Docker no space left on device
When you are using WSL on Windows for building the docker image, you may need check the disk space assigned to WSL (vhd file)  
Reference to [Microsoft Document](https://learn.microsoft.com/en-us/windows/wsl/disk-space#how-to-expand-the-size-of-your-wsl-2-virtual-hard-disk), follow step below to expand the size of WSL2 Virtual Hard Disk  
1. Shutdown all WSL instance  
`wsl.exe --shutdown`  
2. Find the path of your vhdx file  
3. Start diskpart  
`diskpart`  
4. Select your vhdx file  
`Select vdisk file="<pathToVHD>"`  
5. Check assigned disk space for VHD  
`detail vdisk`  
6. Expand the disk space  
`expand vdisk maximum=<sizeInMegaBytes>`  
7. Exit Diskpart  
`exit`  

## Docker Engine failed to run after installed / Stuck at Docker is starting 
1. Try to reinstall Docker & WSL (Tested worked)
``` shell
# Uninstall Docker Desktop via Command
"<Docker-Desktop-Installer>" "uninstall"
```
``` Powershell
# Execute after uninstalled Docker Desktop to clean up
wsl --unregister docker-desktop
wsl --unregister docker-desktop-data
```
2. Switch to Windows Container in Docker Desktop and switch back after Docker Engine started
3. Delete `%appdata%\Docker\settings.json` file, or check if any syntax error in the Json file ([Reference](https://forums.docker.com/t/solved-docker-failed-to-start-docker-desktop-for-windows/106976/7))

# References  
[How to Dockerize a Flask Application
](https://www.freecodecamp.org/news/how-to-dockerize-a-flask-app/)  
[Push error - requested access to the resource is denied](https://forums.docker.com/t/docker-push-error-requested-access-to-the-resource-is-denied/64468/10)  
[Install Docker on Windows Server 2019](https://4sysops.com/archives/install-docker-on-windows-server-2019/)  
[How to change docker root data directory](https://tienbm90.medium.com/how-to-change-docker-root-data-directory-89a39be1a70b)  
[How to Change Docker Data Root Path on Windows 10](https://kontext.tech/article/1216/how-to-change-docker-data-root-path-on-windows-10)  
[Change Docker Data Root on command line](https://forums.docker.com/t/how-could-i-install-docker-for-windows-on-drive-e-my-ssd-c-is-full/52347/3)  
[Re-register the docker service](https://github.com/moby/moby/issues/27696#issue-184965250)  
[Access an NVIDIA GPU](https://docs.docker.com/engine/reference/commandline/run/#gpus)  
[Dockerize .Net Framework Application](https://github.com/ovishesh/Docker-NET472#running-a-simple-aspnet-472-framework-web-application-on-docker)  
[Azure Container Instances documentation](https://learn.microsoft.com/en-us/azure/container-instances/?view=form-recog-3.0.0)  
[Session 1: Docker : Instructor-led Live Training on Docker Container | Basic to Expert](https://www.youtube.com/watch?v=-lpDRE3Fcj0)  
[Docker内存资源限制](https://jimmysong.io/docker-handbook/docs/memory_resource_limit.html)  
[Docker 启动](https://yeasy.gitbook.io/docker_practice/container/run)  
[《Docker —— 從入門到實踐­》正體中文版](https://philipzheng.gitbook.io/docker_practice)  
[Docker 入门 到部署Web 程序- (阿里面试常用的docker命令和优点)](https://www.cnblogs.com/aspirant/p/8808809.html)  
[docker-compose、docker stack前世今生](https://www.cnblogs.com/JulianHuang/p/11599170.html)  
[docker-compose是个好东西，越用越香](https://www.cnblogs.com/JulianHuang/p/10919346.html)  



# Docker Lifecycle
![Docker Lifecycle Img](https://miro.medium.com/v2/resize:fit:828/format:webp/1*djgbdaqV3oR40wbGTQYk3w.png)

## Docker Lifecycle Reference
- [docker events](https://docs.docker.com/engine/reference/commandline/events/)
- [The Docker Container Lifecycle | Docker made easy #3](https://medium.com/techmormo/the-docker-container-lifecycle-docker-made-easy-part-3-1452764263ca)
- [What is Docker Container Lifecycle? A Complete Guide](https://www.theknowledgeacademy.com/blog/docker-container-lifecyle/)

# Volumes
[[Day 20] 如何保存 Container 中資料 - Volumes](https://ithelp.ithome.com.tw/articles/10196428)  

# Configuration
[Day 9 - 攥寫設定能不學嗎：yaml](https://ithelp.ithome.com.tw/articles/10193509)  