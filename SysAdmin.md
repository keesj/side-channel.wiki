# Sysadim stuff

## backup

rdiff-backup



# Hacking the network kinda safely

* Create an account (fwd) on the local machine that does not have any meaningfull permissions

* Allow ssh access from user to unprivileged account : ssh fwd@localhost should work

* ssh to the machine that has no network and open a forward to your local ssh port and also enable your forward agent:
```
   ssh -A -R 127.0.0.1:2222:127.0.0.1:22 
   ssh -p 2222 fwd@localhost
```
should work

```
   # in ssh/config speak 
# mymachine
Host server
User kees.jongenburger
ForwardAgent yes
RemoteForward 2222 localhost:22

# remote machine
Host forwarch-machine-alias
User fwd
HostName 127.0.0.1
Port 2222
DynamicForward 1080

```

 

* Install proxychains on the remote-machine (apt-get download proxychains locally followed by scp *.deb to remote machine and dpkg -i *.deb)
```
apt-get download proxychains
scp *.deb server:
root@server> dpkg -i *.deb
```

* Configure proxychain: edit /etc/proxychains.conf so the last line looks like   
```
socks5     127.0.0.1 1080
```

* Start a sock5 proxy on the remote server (this requires to commands)
```
ssh -A -R 127.0.0.1:2222:127.0.0.1:22 remote-machine
ssh -D 1080 -p 2222 fwd@localhost
```

*  apt-get install what you want using
```
proxychains apt-get update
proxychains apt-get upgrade
```

# Disk Full!

Normally I do a du -k | sort -n to find the biggest files in the system and do a quick cleanup. The best utility I think remains kdirstat but it is becomming hard to install. If du -k | sort -n does not work I normally end up rediscovering ncdu. the pretty near command line interface to find big files