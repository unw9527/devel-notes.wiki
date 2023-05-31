## Steps
1. Install docker on the remote server: `sudo apt-get install docker`
1. Download the docker extension for vscode.
1. **Important:** Grant permission to the user you are using: `sudo chmod 666 /var/run/docker.sock` 
1. Start the container by `docker run -it -d --name={YOUR CONTAINER NAME} --gpus=all {YOUR DOCKER IMAGE}`
    * Map your host files to the container by adding `-v <host directory>:<container directory>`. You can add multiple mappings.
    *  `--ulimit memlock=-1 --ulimit stack=67108864 --net=host --ipc=host`

*After starting the container, you can use the docker extension to attach the shell to vscode. It will create a new window for the container. Then you can save the workspace as a shortcut locally. Next time when you log in, you can just click the shortcut.*

## Troubleshooting
You might find this error when starting the container for the first time:
```bash
docker: Error response from daemon: could not select device driver "" with capabilities: [[gpu]]
```

It simply means nvidia-container-toolkit is not installed on your remote server. Install it by:
```bash
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list

sudo apt-get update && sudo apt-get install -y nvidia-container-toolkit
sudo systemctl restart docker
```
And it will work. *Note:* The installation guide from Nvidia official website [does not work](https://github.com/NVIDIA/nvidia-docker/issues/1238).


***


## Notes on the arguments
You can add more arguments when creating the container. An example can be found [here](https://github.com/unw9527/devel-notes/blob/main/docker-run.sh).

Explanation:
* `-d`: This flag stands for "detached" mode, which means the container runs in the background and doesn't attach to your current terminal session. It allows you to continue using your terminal while the container runs.
* `--privileged`: This flag gives the container full access to the host system's devices and capabilities. It allows the container to perform privileged operations that would otherwise be restricted.
* `--cap-add=ALL`: This flag grants all Linux capabilities to the container. Linux capabilities provide fine-grained privileges to processes running on the system.
* `--net=host`: This flag shares the network namespace of the host with the container. It allows the container to use the host network stack **directly**, enabling access to network services without the need for port mapping.
* `--ipc=host`: This flag shares the IPC (Inter-Process Communication) namespace of the host with the container. It allows processes in the container to communicate with processes on the host using mechanisms like shared memory.



