
# 簡単にやるならこう
```
ssh-add <path-to-privkey>
ssh -J gce@34.85.46.94 gce@35.221.110.242 # 第1引数が踏み台
```

# VSCode Remoteで使うなら`~/.ssh/config`にこれを追記
```
Host isucon-bastion
   HostName <ip-humidai>
   IdentityFile <path-to-privkey>
   User <user>

Host isucon-server
   ProxyJump isucon-bastion
   User <user>
   IdentityFile <path-to-privkey>
   HostName <ip-server>
   LocalForward localhost:10443 localhost:443
```

これを書くと `ssh isucon-server`でログインできる