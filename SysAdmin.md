# Sysadim stuff

## backup

rdiff-backup


## Network restrictions (APT)

/etc/apt/conf.d/ something proxy does not work

ssh server
ssh -D 1080 my.home.server.com (socks 5 proxy running on server)

### install tsocks 

mymachine:
cd /tmp
apt-get download tsocks
scp *.deb server:

on server:
dpkg -i *.deb

vi /etc/tsocks.conf 
server = 127.0.0.1
server_type = 5
server_port = 1080 

next 
tsocks apt-get update bla bla

### pip / python

pip does not work with tsocks

tsocks apt-get install proxychains
vi /etc/proxychains.conf
socks5 	127.0.0.1 1080