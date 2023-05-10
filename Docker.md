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
`docker login -u "[USER_NAME]" -p "[PASSWORD]" docker.io  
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

## References  
[How to Dockerize a Flask Application
](https://www.freecodecamp.org/news/how-to-dockerize-a-flask-app/)  
[Push error - requested access to the resource is denied](https://forums.docker.com/t/docker-push-error-requested-access-to-the-resource-is-denied/64468/10)  
