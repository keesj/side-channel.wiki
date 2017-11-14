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
   LocalForward 2222 127.0.0.1:22
   ForwardAgent Yes
   
   # server
   Host forwarch-machine-alias
   HostName 127.0.0.0
   User fwd
   Port 2222
   DynamicProxy 1080  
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