### Reference
* [VRRP协议介绍](http://bbs.nanjimao.com/thread-790-1-1.html)
* [keepalived 原理与实践精讲](http://bbs.nanjimao.com/thread-845-1-1.html)
* [keepalived documents](http://www.keepalived.org/documentation.html)

## Install keepalived MySQL
### Install keepalived
1. Install dependency.

 `apt-get install openssl libssl-dev` 

2. Configure and compile.

 `./configure --prefix=/opt/keepalived; make`

3. Install.

 `make install`

 `mkdir -p /etc/keepalived;  cd /opt/keepalived`

 `cp etc/keepalived/* /etc/keepalived/ -r`

 `cp etc/rc.d/init.d/keepalived /etc/init.d/`

 `cp sbin/keepalived /sbin/`

 `cp bin/genhash /bin/`
