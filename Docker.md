# Docker
![Docker](https://www.freecodecamp.org/news/content/images/size/w1000/2021/11/docker-illustration-2.png)

## Installation
- Docker Hub / Docker Windows  
To start using Docker, you must install the Docker first  
You could find the installer on [Docker offical website](https://www.docker.com/)  
- WSL (WSL2)  
Install WSL2 Linux Core Update Patch from [Microsoft](https://learn.microsoft.com/zh-tw/windows/wsl/install-manual#step-4---download-the-linux-kernel-update-package)  
[Download MSI Installer](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)  
Or you can execute command `wsl --update` to install the WSL

## Docker Container
- Include dependency, code

## Docker Image
- Dockerfile that specific how the application run

### Choose your Python Image on Docker Hub
[Docker Hub - Python Image](https://hub.docker.com/_/python)  

## Build Docker Image
- Using Command Line  
  Execute `docker build --tag [YOUR TAG FOR THE IMAGE]`  
- Visual Studio Code  
  Install the Docker extension  
Then, right-click on the Dockerfile and select "Build Image..." option  
![image](https://user-images.githubusercontent.com/12830221/237058375-e26008a3-6c3d-4ac0-9e5a-422d71a9de15.png)  
Insert the Image Tag, and the build will be started  
![image](https://user-images.githubusercontent.com/12830221/237058537-1cab1e83-4b03-4d34-a242-ff754ec08dbf.png)  

## Run Image
Execute the command `docker images` to show all available images  
Then execute command `docker run` or `docker run [IMAGE_NAME]` to run the image  
Options:  
- `-d`: Run in detached mode
- `-p`: Specify the port to be exposed

## Docker Command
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

## Change docker build location on Windows
Go to folder `%USERPROFILE%\.docker` and create/open `daemon.json` file  
Add below json content into the file  
```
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

## Change Docker Data Root on command line  
Locate and add dockerd folder to your PATH parameter  
The dockerd should locate at `C:\Program Files\Docker\Docker\resources` by default  
```Command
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


## References  
[How to Dockerize a Flask Application
](https://www.freecodecamp.org/news/how-to-dockerize-a-flask-app/)  
[Push error - requested access to the resource is denied](https://forums.docker.com/t/docker-push-error-requested-access-to-the-resource-is-denied/64468/10)  
[Install Docker on Windows Server 2019](https://4sysops.com/archives/install-docker-on-windows-server-2019/)  
[How to change docker root data directory](https://tienbm90.medium.com/how-to-change-docker-root-data-directory-89a39be1a70b)  
[How to Change Docker Data Root Path on Windows 10](https://kontext.tech/article/1216/how-to-change-docker-data-root-path-on-windows-10)  
[Change Docker Data Root on command line](https://forums.docker.com/t/how-could-i-install-docker-for-windows-on-drive-e-my-ssd-c-is-full/52347/3)  
[Re-register the docker service](https://github.com/moby/moby/issues/27696#issue-184965250)  
