1. Install docker on the remote server: `sudo apt-get install docker`
1. Download the docker extension for vscode.
1. **Important:** Grant permission to the user you are using: `sudo chmod 666 /var/run/docker.sock` [^1]
1. Start the container by `docker run -it -d --name={YOUR CONTAINER NAME} --gpus=all {YOUR DOCKER IMAGE}`
    * Map your host files to the container by adding `-v <host directory>:<container directory>`. You can add multiple mappings.
    * Can add other arguments such as `--privileged --cap-add=ALL --ulimit memlock=-1 --ulimit stack=67108864 --net=host --ipc=host`

After starting the container, you can use the docker extension to attach the shell to vscode. It will create a new window for the container. Then you can save the workspace as a shortcut locally. Next time when you log in, you can just click the shortcut.


[^1]: first
