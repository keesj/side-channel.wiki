# Sysadim stuff

## backup

rdiff-backup



# Hacking the network kinda safely

Create an account (fwd) on the local machine that does not have any meaningfull permissions

Allow ssh access from user to unprivileged account : ssh fwd@localhost should work

ssh to the machine that has no network and open a forward to your local ssh port and also enable your forward agent:


```
ssh -A -R 127.0.0.1:2222:127.0.0.1:22 
ssh -p 2222 fwd@localhost
```
should work. to automate the process you can create two .ssh/config files one on your local machine

```
# When we type "ssh server" connect to the server. 
# First of open a port forward on the server so that typing 
# "ssh localhost 2222" on the server will connect to our local machine.
# port 22.
#
# With the forward agent (because we previously allows to ssh fwd@localhost
# with an ssh key) we will not need to enter a password to login from the 
# server back to our local machine
Host server
ForwardAgent yes
RemoteForward 2222 localhost:22
```

```
# On the server / remove machine we create a ssh config file
# and with this file we make sure that when we connect back to our local 
# machine we also allo dymamic port forward (We are creating a socks server)
Host fwd
User fwd
HostName 127.0.0.1
Port 2222
DynamicForward 1080
```

# ssh key in combo with agent.

it is possible to configure **the public key** to use 

```
Host USER1.git
  User git
  HostName github.com
  IdentityFile ~/.ssh/USER1.id_rsa.pub
```

Install proxychains on the remote-machine (apt-get download proxychains locally followed by scp *.deb to remote machine and dpkg -i *.deb)


```
apt-get download proxychains
scp *.deb server:
root@server> dpkg -i *.deb
```

Configure proxychain: edit /etc/proxychains.conf or .proxychains/proxychains.conf so the last line looks like   


```
socks5     127.0.0.1 1080
```



Start a sock5 proxy on the remote server (this requires to commands)


```
ssh remote-machine
ssh fwd 
```

apt-get install what you want using


```
proxychains apt-get update
proxychains apt-get upgrade
```

## Adding a http proxy on top of the socks proxy.

[Based on this post](https://medium.com/@jamesjefferyuk/how-to-use-npm-behind-a-socks-proxy-c81d6f51dff8) 

```
proxychains apt-get install polipo
append the following to /etc/polipo/config (try polipo -v to get variables or polipo from the command line to see possible errors)
socksParentProxy = 127.0.0.1:1080
socksProxyType = socks5
proxyPort = 8123
```



npm config set proxy http://127.0.0.1:8123
npm config set https-proxy http://127.0.0.1:8123

# Disk Full!

Normally I do a du -k | sort -n to find the biggest files in the system and do a quick cleanup. The best utility I think remains kdirstat but it is becomming hard to install. If du -k | sort -n does not work I normally end up rediscovering ncdu. the pretty near command line interface to find big files

# Screenshots:

shutter is a very nice application to create nice screen shots and it works
much better than say "print screen" of xwd --root | convert - ss.png". In more recent version of x (using wayland) the perl based shutter is no longer fully functional. I am currently testing flameshot 

# http server

```
python2 -m SimpleHTTPServer 8080 
python3 -m http.server 8080
```



gromit-mpx for drawing on the screen


# VPN
OpenVPN.. is really hard

https://www.wireguard.com/ is hot .. and awesome and more

# Resize

Resize a "live" partition (command line)

```
swapoff -a
vim /etc/fstab
fdisk /dev/sda
d 2
w
parted /dev/sda
resizepart 1
400000
resize2fs /dev/sda1
```

