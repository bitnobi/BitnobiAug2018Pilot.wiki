
1. [Hardware Requirements](#hardware-requirements)
1. [Software Prerequisites](#software-prerequisites)
2. [Deploy Bitnobi](#deploy-bitnobi)

# Hardware Requirements
* assumes light evaluation use by a few users.
* 2 CPU cores, 8GB RAM, 80GB disk space. Can be a VM.
* static IP address.

# Software Prerequisites
* Ubuntu 18.04 preferred.
* Windows 10 Pro or Enterprise. Docker will not run on Windows 10 Home, so in this case use Ubuntu running in a VirtualBox.
* Bitnobi is distributed as a docker image and so docker community edition must be installed on your target server. Docker installation instructions can be found at https://www.docker.com/get-docker .


# Deploy Bitnobi
If you have a previously installed Bitnobi container and image you need to either remove it prior to installing a new one.
The docker command `docker ps -a` will list what containers are present and `docker images` will list the images loaded on the server.
```
If you are getting permission errors trying to run docker on linux, please have a look at:
https://docs.docker.com/install/linux/linux-postinstall/#manage-docker-as-a-non-root-user

Type the following commands will remove the bitnobi container and image:
```
docker rm bitnobi
docker rmi bitnobi


