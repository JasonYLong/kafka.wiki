#1.Linux 安装JDK
```
wget http://download.oracle.com/otn-pub/java/jdk/8u171-b11/512cd62ec5174c3487ac17c61aaa89e8/jdk-8u171-linux-x64.tar.gz?AuthParam=1527866073_12b870d631af8170b37415e3666073b7

mkdir -p /usr/local/software/Java
tar -zxvf jdk-8u171-linux-x64.tar.gz -C /usr/local/software/Java

vi /etc/profile
export JAVA_HOME=/usr/local/software/Java/jdk1.8.0_171
export JRE_HOME=/usr/local/software/Java/jdk1.8.0_171/jre
export PATH=$PATH:$JAVA_HOME/bin:$JRE_HOME/bin

将Java添加到bin
update-alternatives --install /usr/bin/java java /usr/local/software/Java/jdk1.8.0_171 300

将Javac添加到bin
update-alternatives --install /usr/bin/javac javac /usr/local/software/Java/jdk1.8.0_171/bin/javac 300

选择JDK版本
update-alternatives --config java
There are 2 programs which provide 'java'.

  Selection    Command
-----------------------------------------------
 + 1           /usr/java/jdk1.8.0_121/jre/bin/java
   2           /usr/local/software/Java/jdk1.8.0_171
Enter to keep the current selection[+], or type selection number: 2

让刚才修改操作立即生效
source /etc/profile

验证
java -version
java version "1.8.0_171"
Java(TM) SE Runtime Environment (build 1.8.0_171-b11)
Java HotSpot(TM) 64-Bit Server VM (build 25.171-b11, mixed mode)
```

#2.Linux搭建ZooKeeper环境
```
mkdir -p /usr/local/software/zookeeper
wget http://mirrors.hust.edu.cn/apache/zookeeper/zookeeper-3.4.12/zookeeper-3.4.12.tar.gz
tar -zxvf zookeeper-3.4.12.tar.gz -C /usr/local/software/zookeeper

cd /usr/local/software/zookeeper/zookeeper-3.4.12/conf
cp zoo_sample.cfg zoo.cfg

mkdir -p /opt/data/zookeeper/data
mkdir -p /opt/data/zookeeper/logs

vi zoo.cfg
dataDir=/opt/data/zookeeper/data
dataLogDir=/opt/data/zookeeper/logs

单机操作,就此结束。

--------------
集群操作
修改3台机器的 /etc/hosts
192.168.2.201  server-1
192.168.2.202  server-2
192.168.2.203  server-3

vi zoo.cfg
server.1=server-1:2888:3888
server.2=server-2:2888:3888
server.3=server-3:2888:3888

拷贝zoo.cfg 到server-2 server-3 上

分别在3台机器创建myid文件
server-1
echo 1 >> /opt/data/zookeeper/data/myid

server-2
echo 2 >> /opt/data/zookeeper/data/myid

server-3
echo 3 >> /opt/data/zookeeper/data/myid

添加ZooKeeper环境变量到/etc/profile
export ZOOKEEPER_HOME=/usr/local/software/zookeeper/zookeeper-3.4.12/

export PATH=$PATH:$ZOOKEEPER_HOME/bin

source /etc/profile

启动zookeeper
zkServer.sh start

检查端口
# ss -tln
0      50                                  :::2181                                                         :::*  

接着启动，server-2 server-3 zookeeper

查看3台zookeeper状态
zkServer.sh status

```

#3. Linux环境安装Kafka
```
wget http://mirrors.hust.edu.cn/apache/kafka/1.1.0/kafka_2.11-1.1.0.tgz
mkdir -p /usr/local/software/kafka
mkdir -p /opt/data/kafka-logs
tar -zxvf kafka_2.11-1.1.0.tgz -C /usr/local/software/kafka

vi /etc/profile
export KAFKA_HOME=/usr/local/software/kafka/kafka_2.11-1.1.0
export PATH=$PATH:$KAFKA_HOME/bin

source /etc/profile

## 单机环境配置
broker.id 要与zookeeper中的myid保持一致
vi /usr/local/software/kafka/kafka_2.11-1.1.0/config/server.properties
broker.id=1
log.dirs=/opt/data/kafka-logs

验证
cd $KAFKA_HOME/bin
kafka-server-start.sh -daemon ../config/server.properties

执行jps命令查看Java进程，
# jps
12784 QuorumPeerMain
13344 Jps
838 Main
13207 Kafka

同时进入$KAFKA_HOME/log目录下，查看server.log会看到KafkaServer启动日志，在启动日志中会记录KafkaServer启动时加载的配置信息。

通过zookeeper客户端登陆ZooKeeper查看目录结构
zkCli.sh -server localhost:2181             #登陆ZooKeeper
ls /                                         #查看ZooKeeper目录结构
[cluster, controller, controller_epoch, brokers, zookeeper, admin, isr_change_notification, consumers, log_dir_event_notification, latest_producer_id_block, config]
ls /brokers/ids      #查看已启动的代理节点
[1]                  #已启动的代理节点对应的brokerid

-------------------------------------
## kafka伪分布式环境部署
cd /usr/local/software/kafka/kafka_2.11-1.1.0/config/
cp server.properties server-0.properties

mkdir -p /opt/data/kafka-logs/broker-0
vi server-0.properties
broker.id=0
log.dirs=/opt/data/kafka-logs/broker-0
port=9093

cd $KAFKA_HOME/bin
kafka-server-start.sh -daemon ../config/server.properties
kafka-server-start.sh -daemon ../config/server-0.properties
这样一台机器上启动多个代理的伪分布式环境安装配置完毕。

# jps
12784 QuorumPeerMain
13872 Jps
13207 Kafka
13854 Kafka

## kafka集群环境搭建
3台机器只需保证如下配置不同即可
vi /usr/local/software/kafka/kafka_2.11-1.1.0/config/server.properties
broker.id=1
log.dirs=/opt/data/kafka-logs/broker-1
port=9092
zookeeper.connect=server-1:2181,server-2:2181,server-3:2181
host.name=192.168.2.200

3台机器，分别启动
cd $KAFKA_HOME/bin
kafka-server-start.sh -daemon ../config/server.properties

netstat -an|grep 9092

```

#4.Kafka Manager安装
```
这个管理工具可以很容易地发现分布在集群中的哪些topic分布不均匀，或者是分区在整个集群分布不均匀的的情况。它支持管理多个集群、选择副本、副本重新分配以及创建Topic。同时，这个管理工具也是一个非常好的可以快速浏览这个集群的工具.

下载编译打包
git clone https://github.com/yahoo/kafka-manager
cd kafka-manager
./sbt clean dist

-------------
直接下载kafka-manager包
mkdir -p /usr/local/software/kafka-manager
wget http://download.wolfogre.com/kafka-manager/kafka-manager-1.3.3.17.zip
unzip kafka-manager-1.3.3.17.zip -d /usr/local/software/kafka-manager

cd /usr/local/software/kafka-manager/kafka-manager-1.3.3.17/conf
vi application.conf
kafka-manager.zkhosts="salve1:2181,salve2:2181,salve3:2181"
http.port=9000  #默认端口为9000

启动
cd /usr/local/software/kafka-manager/kafka-manager-1.3.3.17
nohup bin/kafka-manager -Dconfig.file=conf/application.conf  &

检查端口
netstat -an|grep 9000

关闭kafka manager
jps
17412 ProdServerStart

kill -9 17412
然后，cd /usr/local/software/kafka-manager/kafka-manager-1.3.3.17
删除RUNNING_PID文件
rm -f RUNNING_PID

访问kafka-manager
网络访问  http://localhost:9000

配置CLUSTER
点击【Cluster】--> 【Add Cluster】
填写 [Cluster Name] ---> kafka-cluster1
     [Cluster Zookeeper Hosts]  ---> server-1:2181,server-2:2181,server-3:2181
其他默认，点击【Save】
```
#5. kafka 主题
```
创建主题
kafka-topics.sh --create --zookeeper server-1:2181,server-2:2181,server-3:2181 --replication-factor 2 --partitions 3 --topic log-format

修改段大小及索引跨度配置
kafka-topics.sh --zookeeper server-1:2181,server-2:2181,server-3:2181 --alter --topic log-format --config segment.bytes=1024 --config index.interval.bytes=100

连接zookeeper
zkCli.sh -server server-1:2181
zookeeper客户端查看分区及副本元数据
get /brokers/topics/log-format
{"version":1,"partitions":{"2":[3,1],"1":[2,3],"0":[1,2]}}
查看分区状态信息
get /brokers/topics/log-format/partitions/2/state
{"controller_epoch":1,"leader":3,"version":1,"leader_epoch":0,"isr":[3,1]}

controller_epoch: 集群的控制器选举次数，初始值为0
leader：表示该分区Leader选举次数，初始值为0
isr: 表示同步副本的代理编号列表

查看主题分区及副本分布信息
kafka-topics.sh --describe --zookeeper server-1:2181,server-2:2181,server-3:2181 --topic log-format
Topic:log-format        PartitionCount:3        ReplicationFactor:2     Configs:index.interval.bytes=100,segment.bytes=1024
        Topic: log-format       Partition: 0    Leader: 1       Replicas: 1,2   Isr: 1,2
        Topic: log-format       Partition: 1    Leader: 2       Replicas: 2,3   Isr: 2,3
        Topic: log-format       Partition: 2    Leader: 3       Replicas: 3,1   Isr: 3,1
```


