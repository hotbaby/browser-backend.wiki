## Reference
* [keepalived documents](http://www.keepalived.org/documentation.html)
* [VRRP协议介绍](http://bbs.nanjimao.com/thread-790-1-1.html)
* [keepalived 原理与实践精讲](http://bbs.nanjimao.com/thread-845-1-1.html)
* [keepalived 双机热备HA实践](http://bbs.nanjimao.com/thread-855-1-1.html)

## MySQL双主服务器

## keepalived双机热备
###应用场景
数据库作为数据的载体，存储了后端所有的数据，数据库服务器宕机会导致所有整个后端服务的不可用。因此，对于构建高可用的数据存储服务对于后端架构至关重要。本文档描述了如何通过MySQL+keepalived构建高可用的关系型数据存储服务。
###网络拓扑

###搭建环境
####安装keepalived
`apt-get install keepalived`
####配置keepalived
`vim /etc/keepalived/keepalived.conf`
>
global_defs
{
    notification_email {
        admin@example.com
        admin@ywlm.net
    }
    notification_email_from admin@example.com
    smtp_server 127.0.0.1
    stmp_connect_timeout 30
    router_id lnmp_node1
}

vrrp_instance lnmp {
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

###测试环境
