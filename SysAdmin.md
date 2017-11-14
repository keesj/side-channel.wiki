# Sysadim stuff

## backup

rdiff-backup



Hacking the network kinda safely

(1) Create an account (fwd) on the local machine that does not have any meaningfull permissions

(2) Allow ssh access from user to unprivileged account : ssh fwd@localhost should work

(3) ssh to the machine that has no network and open a forward to your local ssh port and also enable your forward agent:

ssh -A -R 127.0.0.1:2222:127.0.0.1:22 remote-machine followed by ssh -p 2222 fwd@localhost should work

 

 

(4) install proxychains on the remote-machine (apt-get download proxychains locally followed by scp *.deb to remote machine and dpkg -i *.deb)

(5) Configure proxychain: edit /etc/proxychains.conf so the last line looks like   

 

socks5     127.0.0.1 1080

(6) Start a sock5 proxy on the remote server (this requires to commands)

ssh -A -R 127.0.0.1:2222:127.0.0.1:22 remote-machine

ssh -D 1080 -p 2222 fwd@localhost

(7)  apt-get install what you want using

proxychains apt-get update

proxychains apt-get upgrade