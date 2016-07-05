## Reference
* [keepalived documents](http://www.keepalived.org/documentation.html)
* [VRRP协议介绍](http://bbs.nanjimao.com/thread-790-1-1.html)
* [keepalived 原理与实践精讲](http://bbs.nanjimao.com/thread-845-1-1.html)
* [keepalived 双机热备HA实践](http://bbs.nanjimao.com/thread-855-1-1.html)

## MySQL双主服务器
TODO 
## keepalived双机热备
###应用场景
数据库作为数据的载体，存储了后端所有的数据，数据库服务器宕机会导致所有整个后端服务的不可用。因此，对于构建高可用的数据存储服务对于后端架构至关重要。本文档描述了如何通过MySQL+keepalived构建高可用的关系型数据存储服务。
###网络拓扑
TODO
###搭建环境
####安装keepalived
操作系统： Ubuntu 14.04

>
`apt-get install keepalived`

####配置keepalived
MySQL Master节点keepalived配置
`vim /etc/keepalived/keepalived.conf`

>
```tex
global_defs
{
    notification_email {
        admin@example.com
        admin@ywlm.net
    }
    notification_email_from admin@example.com
    smtp_server 127.0.0.1
    stmp_connect_timeout 30
    router_id mysql_node
}
vrrp_instance mysql {
    state MASTER
    interface eth0
    virtual_router_id 100
    priority 100
    advert_int 5
    track_interface {
        eth0
    }
    authentication {
        auth_type PASS
        auth_pass 123456
    }
    virtual_ipaddress {
        192.168.1.220
    }
}
```

MySQL Backup节点keepalived配置
`vim /etc/keepalived/keepalived.conf`

>
```tex
global_defs
{
    notification_email {
        admin@example.com
        admin@ywlm.net
    }
    notification_email_from admin@example.com
    smtp_server 127.0.0.1
    stmp_connect_timeout 30
    router_id mysql_node
}
vrrp_instance mysql {
    state MASTER
    interface eth0
    virtual_router_id 100
    priority 150
    advert_int 5
    track_interface {
        eth0
    }
    authentication {
        auth_type PASS
        auth_pass 123456
    }
    virtual_ipaddress {
        192.168.1.220
    }
}
```

###测试环境
分别启动Master, Backup节点的keepalived
>
`/etc/init.d/keepalived start`

场景1：ping Virtual IP， 能够ping通  
场景2：shutdown Master节点的keeplived(或直接关机)，ping Virtual IP，能够ping通，如果能够ping通，`arp -n`查看virtual IP对应的MAC地址  
场景3： 启动Master节点的keepalived，ping virtual IP，能够ping通过，如果能ping通，`arp -n` 查看virtual IP对应的MAC地址  
