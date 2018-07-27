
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
Log into the server and open a terminal window for the following steps. 

If you have a previously installed Bitnobi container and image you need to either remove it prior to installing a new one.
The docker command `docker ps -a` will list what containers are present and `docker images` will list the images loaded on the server.

If you are getting permission errors trying to run docker on linux, please have a look at:
https://docs.docker.com/install/linux/linux-postinstall/#manage-docker-as-a-non-root-user

Type the following commands will remove the bitnobi container and image:
```
docker rm bitnobi
docker rmi bitnobi
```

The following command will create a new container from the bitnobi docker image and run it:
```
docker run -it \
-p 8000:8000 -p 8888:8888 \
--name bitnobi \
--mount type=bind,source="$(pwd)"/bitnobiBackup,target=/home/Bitnobi-V1/backup \
--mount type=bind,source=/etc/localtime,target=/etc/localtime,readonly \
bitnobi /bin/bash
```

* The -p options expose port 8000 for the main Bitnobi UI and port 8888 for the Jupyter notebooks server.
* The --name option gives the name "bitnobi" to the new docker container
* the --mount localtime option causes the container to use the same timezone as the host
* the --mount bitnobiBackup option causes the backup directory in the container to map to the bitnobiBackup directory in the host. This allows to bitnobiBackup command to store backups in the host filesystem rather than inside the container.


Once you have executed the `docker run` command, your terminal will attach to a `bash` shell running in your new container. Any commands that you type now will be executed in the container.

Now we need to start the Bitnobi processes in the container. Enter the following command:
```
./startScript.sh
```
this will start several processes and should generate the output similar to:
```
┌────────────────┬────┬──────┬─────┬────────┬─────────┬────────┬───────┬───────────┬──────┬──────────┐
│ App name       │ id │ mode │ pid │ status │ restart │ uptime │ cpu   │ mem       │ user │ watching │
├────────────────┼────┼──────┼─────┼────────┼─────────┼────────┼───────┼───────────┼──────┼──────────┤
│ auditServer    │ 1  │ fork │ 47  │ online │ 0       │ 1s     │ 0%    │ 54.6 MB   │ root │ disabled │
│ mongod         │ 0  │ fork │ 23  │ online │ 0       │ 5s     │ 0%    │ 77.7 MB   │ root │ disabled │
│ server         │ 2  │ fork │ 63  │ online │ 0       │ 1s     │ 38.5% │ 37.6 MB   │ root │ disabled │
│ workflowserver │ 3  │ fork │ 80  │ online │ 0       │ 0s     │ 0%    │ 11.6 MB   │ root │ disabled │
└────────────────┴────┴──────┴─────┴────────┴─────────┴────────┴───────┴───────────┴──────┴──────────┘
 Use `pm2 show <id|name>` to get more details about an app
```



