
***
### 基础环境
 系统：centos 7.5

 Mysql:8.0.11 

 Mysqlshell: 8.0.11 

 Mysql router: 8.0.11 

### 架构：
192.168.3.70 myrouter1 Keepalived、MySQL-shell、MySQL-Router、MySQL-client

192.168.3.71 myrouter2 Keepalived、MySQL-shell、MySQL-Router、MySQL-client

192.168.3.72 mysql3 MySQL服务端、MySQL-shell

192.168.3.73 mysql4 MySQL服务端、MySQL-shell

192.168.3.74 mysql5 MySQL服务端、MySQL-shell

### 防火墙和selinux关闭：

(1)、关闭SElinux
setenforce 0
修改/etc/selinux/config

                        vim /etc/selinux/config
                        SELINUX=disabled

(2)、关闭防火墙

                systemctl stop firewalld
                        systemctl disable firewalld

### sysctl.conf 优化：

      cat>>/etc/sysctl.conf <<EOF
      fs.aio-max-nr = 1048576
      fs.file-max = 681574400
      kernel.shmmax = 137438953472 
      kernel.shmmni = 4096
      kernel.sem = 250 32000 100 200
      net.ipv4.ip_local_port_range = 9000 65000
      net.core.rmem_default = 262144
      net.core.rmem_max = 4194304
      net.core.wmem_default = 262144
      net.core.wmem_max = 1048586
      EOF

### limit 优化：

>       cat>>/etc/security/limits.conf <<EOF
>       mysql soft nproc 65536
>       mysql hard nproc 65536
>       mysql soft nofile 65536
>       mysql hard nofile 65536
>       EOF

>       cat>>/etc/pam.d/login <<EOF
>       session required /lib/security/pam_limits.so
>       session required pam_limits.so
>       EOF

>       cat>>/etc/profile<<EOF
>       if [ $USER = "mysql" ]; then
>       ulimit -u 16384 -n 65536
>       fi
>       EOF
>      
>       source /etc/profile

### 软件包依赖

      yum -y install gcc glibc libaio libstdc++ libstdc libncurses ld-linux wget

### 安装mysql软件（sql 节点）

      wget https://repo.mysql.com//mysql80-community-release-el7-1.noarch.rpm
      rpm -ivh mysql80-community-release-el7-1.noarch.rpm
      yum install mysql-community-server
      yum install mysql-router
      yum install mysql-shell

      

