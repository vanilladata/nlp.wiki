#1.环境
* ES版本:elasticsearch-5.5.2.tar

* JDK:1.8.0_101

  > 使用```java -version```查看jkd版本
  >
  > [JDK1.8官方下载地址](http://www.oracle.com/technetwork/cn/java/javase/downloads/jdk8-downloads-2133151-zhs.html "下载地址")

* Linux 服务器:

  > server01:192.168.0.21
  >
  > server02:192.168.0.22
  >
  > server03:192.168.0.25

> 使用三个节点搭建成为一个ES集群

# 2. 部署

​	`确认环境没有问题后，就可以开始部署了`


## 2.1下载ES

* 下载ES

  ```
  #下载ES
  curl -L -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.5.2.tar.gz

  #解压
  tar -zxvf elasticsearch-5.5.2.tar.gz
  解压后将产生一个elasticsearch-5.5.2的新目录

  #重命名文件夹为：elasticsearch
  mv elasticsearch-5.5.2 elasticsearch
  ```
## 2.2安装

*    设置hosts文件:

     ```
     #将192.168.0.21 主机名 设置成为 server01
     #将192.168.0.22 主机名 设置成为 server02
     #将192.168.0.25 主机名 设置成为 server03
     ```

*    创建es用户:

                                                            sudo useradd es

*    创建ES目录:

                           ​```
                           #目录结构
                           es--+
                           +--data：es数据存放目录
                           +--logs：es日记记录目录
                           +--elasticsearch：ES安装包解压目录
                           +--elasticsearch-5.5.2.tar.gz：ES安装包
                           
                           #1.创建es目录
                           #2.将ES的压缩包和解压后的文件夹移到es目录下
                           #3.创建数据目录:data
                           #4.创建日志目录:logs
                                            ```

*    改变目录属主

                                         ```
                                         chown -R es:es ./es
                                         ```

*    修改es配置文件

                           #1.修改集群名称:
                           cluster.name: 3i_es_cluster
                           
                           #2.修改node名称
                           server01上面的修改为:
                           node.name: 3i_es_node_01
                           server02上面的修改为:
                           node.name: 3i_es_node_02
                           server03上面的修改为:
                           node.name: 3i_es_node_03
                           
                           #3.修改数据路径:
                           path.data: /home/data/es/data
                           
                           #4.修改日志路径:
                           path.logs: /home/data/es/logs
                           
                           #5.LockMemory:
                           bootstrap.mlockall: true
                           
                           #6.本机ip: network.host 注意三个机器配置不同, 分贝配置为对应机器的内网ip
                           server01:
                           network.host: 192.168.0.21
                           server02:
                           network.host: 192.168.0.22
                           server03:
                           network.host: 192.168.0.25
                           
                           #7.Discovery配置: 三个几点配置相同
                           discovery.zen.ping.unicast.hosts: ["192.168.0.21", "192.168.0.22"]
                           discovery.zen.minimum_master_nodes: 2

*    修改JVM配置:

                        #修改 es/elasticsearch/conf/jvm.options文件 根据自己需求指定内存大小
                        -Xms2g #初始化内存
                        -Xmx2g #最大内存

*    优化配置
         #针对每台机器进行设置
         #修改 /etc/security/limits.conf 文件
             # 1. vi /etc/security/limits.conf
             # 2.加人以下内容:
                 es soft memlock unlimited
                 es hard memlock unlimited
                 es soft nofile 204800
                 es hard nofile 204800
                 x soft nofile 65536
                 x hard nofile 131072
                 x soft nproc 2048
                 x hard nproc 4096
            
         # 修改20-nproc.conf配置文件(不同系统改文件名可能不同)
             # 1. vi /etc/security/limits.d/20-nproc.conf
             # 2. 加入下面内容:
                 x    soft    nproc     4096
         
         # 修改sysctl.conf配置:
             # 1.vi /etc/sysctl.conf
             # 2.加入下面内容:
                 vm.max_map_count=655360


# 2.3.启动集群：

    #1.进入es/elasticsearch 目录
     	cd es/elasticsearch
    #2.运行下面的命令:
     	nohup ./bin/elasticsearch > /dev/null 2>&1 &
    #3.执行命令:
     	sysctl -p

# 2.4 检查集群状态

  ```
http://192.168.0.21:9200/_cluster/health?pretty
  ```