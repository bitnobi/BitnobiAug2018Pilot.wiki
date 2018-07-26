
1. [Hardware Requirements](#hardware-requirements)
1. [Software Prerequisites](#software-prerequisites)
2. [Deploy Bitnobi](#deploy-bitnobi)

# Hardware Requirements

# Software Prerequisites
* docker must be installed on your target server

* Ubuntu 18.04 preferred.
* Windows 10 Pro or Enterprise. Docker will not run on Windows 10 Home, so in this case use Ubuntu running in a VirtualBox.
* Bitnobi is distributed as a docker image and so docker community edition must be installed on your target server. Docker installation instructions can be found at https://www.docker.com/get-docker .


# Deploy Bitnobi
If you have a previously installed Bitnobi container and image you need to either remove it or rename it prior to installing a new one.

To remove a previous Bitnobi container and image type the following in your command console:
```
docker rm bitnobi
docker rmi bitnobi819/bitnobi
```

To rename a previous Bitnobi container and image type the following in your command console:
```
docker rename bitnobi bitnobiV1
docker tag bitnobi819/bitnobi bitnobV1Img
docker rmi bitnobi819/bitnobi
```

