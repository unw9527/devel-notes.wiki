## Use rsa
1. `ssh-keygen -t rsa`. Skip this step if you have already generated a public rsa on your local machine.
2. If you have the directory `.ssh` under your home folder on the remote server, skip this step. Otherwise, create it.
3. `scp ~/.ssh/id_rsa.pub <USER NAME>@<IP OF SERVER>:～/.ssh/authorized_keys`

Done.

## Use an identity file
If you have the identity file, simply put it in `~/.ssh`. Then modify `~/.ssh/config` to specify the identity file. An example shown as below:

```cfg
Host a100-dev
  HostName <IP OF THE SERVER>
  User <USER NAME>
  Port <PORT NUMBER>
  IdentityFile ~/.ssh/a100.key
```

