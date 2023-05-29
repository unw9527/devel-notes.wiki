Part of the steps are from Dr. Changho Hwang's [notes](https://github.com/chhwang/devel-note/wiki/Mount-Azure-blob).

## Download and install Microsoft packages deb
```bash
UBUNTU_VERSION="$(cat /proc/version | sed "s/.*~//" | cut -c1-5)"
wget https://packages.microsoft.com/config/ubuntu/${UBUNTU_VERSION}/packages-microsoft-prod.deb
dpkg -i packages-microsoft-prod.deb
sudo apt-get update
```

## Install blobfuse
```bash
sudo apt-get install blobfuse fuse
```

## Create a config file for mounting
Example:
```cfg
accountName <account name>
containerName <container name>
sasToken <SAS token>
authType SAS
```

Note:
- **Important: Do NOT include the quotation mark of the SAS token in the config.**
- The suffix of the config file is `.cfg`.
- Choose `authType` that suits your need. It does not have to be SAS. Refer to [this example](https://github.com/Azure/azure-storage-fuse/blob/master/connection.cfg) for the supported authorization types.
- Though the official tutorial claims that using `export AZURE_ACCOUNT_NAME=...` will also work, I found that in reality, it often fails. Therefore, it is recommended to use the config file.

## Create the mount point and the directory for temporary files
- Create a folder that will be later used as a mount point to your blob, preferably at your home directory.
- Create another folder that will be used as cache. 
    - The space of the mount point of this folder needs to be sufficient as azure CLI might cache large files in this folder.
    - If you cache this file in a data mount point (e.g. `/data0`), make sure you have the ownership of the cache folder. Normally, data mount points belong to `root`. You can change the ownership using `chown`. Example:
```bash
chown +R <user name>:<group name> </data0/your-cache-folder>
```

The group name is usually the same as the user name, but you can check it with
```bash
id -gn <your user name>
```

## Mount the blob
Now you can mount the blob using
```bash
blobfuse <your blob mount point> --tmp-path=<path to your cache folder> --config-file=<path to your config file>
```

## Troubleshooting
There should not be trouble if following the steps above. But in case there is, you might find yourself creating "failed" mount points which can neither be accessed nor removed (even with `sudo`). The simplest way to resolve this is to restart your machine:
```bash
sudo shutdown -r now
```
After the restart, all mount points including the failed and the succeeded ones will be unmounted.
