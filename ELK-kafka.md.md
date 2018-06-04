# ELK 搭建

```
ELK下载：https://www.elastic.co/downloads/

Elasticsearch 6.2.4
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.2.4.zip

Logstash 6.2.4
wget https://artifacts.elastic.co/downloads/logstash/logstash-6.2.4.zip

Kibana 6.2.4
wget https://artifacts.elastic.co/downloads/kibana/kibana-6.2.4-linux-x86_64.tar.gz

```

## 安装Java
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

## 2. Elasticsearch 安装
```
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.2.4.zip
mkdir -p /usr/local/software/elasticsearch
unzip elasticsearch-6.2.4.zip -d /usr/local/software/elasticsearch

编辑ES的配置文件
vi config/elasticsearch.yml
cluster.name=es_cluster
node.name=node0
path.data=/tmp/elasticsearch/data
path.logs=/tmp/elasticsearch/logs
#当前hostname或IP，我这里是centos2
network.host=centos2
network.port=9200

建议创建一个单独的用户用来运行ElasticSearch
创建elsearch用户组及elsearch用户

groupadd elsearch
useradd elsearch -g elsearch -p elasticsearch
更改elasticsearch文件夹及内部文件的所属用户及组为elsearch:elsearch

chown -R elsearch:elsearch  /usr/local/software/elasticsearch
切换到elsearch用户再启动
su - elsearch
mkdir -p  /tmp/elasticsearch/data
mkdir -p  /tmp/elasticsearch/logs
/usr/local/software/elasticsearch/elasticsearch-6.2.4/bin/elasticsearch

报错max file descriptors [4096] for elasticsearch process likely too low, increase to at least [65536]
max virtual memory areas vm.max_map_count [65530] likely too low, increase to at least [262144]

vi /etc/security/limits.conf 
* soft nofile 65536
* hard nofile 131072
* soft nproc 2048
* hard nproc 4096

vi /etc/sysctl.conf 
vm.max_map_count=655360
sysctl -p

/usr/local/software/elasticsearch/elasticsearch-6.2.4/bin/elasticsearch
可以看到，它跟其他的节点的传输端口为9300，接受HTTP请求的端口为9200。
使用ctrl+C停止。当然，也可以使用后台进程的方式启动ES：

/usr/local/software/elasticsearch/elasticsearch-6.2.4/bin/elasticsearch &

然后可以打开页面localhost:9200 ，可以看到elasticsearch信息

----head 插件没有安装----
下载head插件
wget  https://github.com/mobz/elasticsearch-head/archive/master.zip
mkdir -p /usr/local/software/
unzip master.zip -d /usr/local/software/

chown -R elsearch:elsearch /usr/local/software/elasticsearch-head-master

mkdir -p /usr/local/software/node
wget https://npm.taobao.org/mirrors/node/latest-v4.x/node-v4.4.7-linux-x64.tar.gz
tar -zxvf node-v4.4.7-linux-x64.tar.gz -C /usr/local/software/node

配置下环境变量,编辑/etc/profile添加
vi /etc/profile
export NODE_HOME=/usr/local/software/node/node-v4.4.7-linux-x64
export PATH=$PATH:$NODE_HOME/bin
export NODE_PATH=$NODE_HOME/lib/node_modules

source /etc/profile

安装grunt
grunt是基于Node.js的项目构建工具，可以进行打包压缩、测试、执行等等的工作，head插件就是通过grunt启动
cd /usr/local/software/elasticsearch-head-master
npm install -g grunt-cli  //执行后会生成node_modules文件夹

检查是否安装成功
# grunt -version
grunt-cli v1.2.0

修改head插件源码
修改服务器监听地址:Gruntfile.js
vi Gruntfile.js
connect: {
                        server: {
                                options: {
                                        port: 9100,
                                        base: '.',
                                        keepalive: true,
                                        hostname: '*'
                                }
                        }

修改连接地址：_site/app.js
vi _site/app.js
this.base_uri = this.config.base_uri || this.prefs.get("app-base_uri") || "http://localhost:9200";
改为
this.base_uri = this.config.base_uri || this.prefs.get("app-base_uri") || "http://实际IP:9200";

运行head
在elasticsearch-head-master目录下
npm install(安装下载下来的包)
grunt server

访问http://xxx:9100
http://server-4:9100/
可以看到，现在，ES集群中没有index，也没有type，因此这两条是空的。

----
```

##3. Logstash安装
```
wget https://artifacts.elastic.co/downloads/logstash/logstash-6.2.4.zip
mkdir -p /usr/local/software/logstash
unzip logstash-6.2.4.zip -d /usr/local/software/logstash

验证logstash安装是否成功
cd /usr/local/software/logstash/logstash-6.2.4/bin
./logstash -e 'input{stdin{}}output{stdout{codec=>rubydebug}}'
以上命令指定从控制台接收输入，并输出到控制台
在控制台输入hello world
hello world
{
          "host" => "server-4",
       "message" => "hello world",
    "@timestamp" => 2018-06-01T16:36:41.049Z,
      "@version" => "1"
}

```

##4. Kibana安装配置
```
wget https://artifacts.elastic.co/downloads/kibana/kibana-6.2.4-linux-x86_64.tar.gz
mkdir -p /usr/local/software/kibana
tar -zxvf kibana-6.2.4-linux-x86_64.tar.gz -C /usr/local/software/kibana

cd /usr/local/software/kibana/kibana-6.2.4-linux-x86_64
vi config/kibana.yml
server.port: 5601
server.host: "server-4"
elasticsearch.url: http://server-4:9200
kibana.index: “.kibana”

启动kibana
nohup ./bin/kibana >> kibana.log &

页面访问
http://server-4:9200

关闭kibana
lsof -i:5601
kill -9 kibana

```

##5.Kafka与logstash整合
```
创建一个主题
kafka-topics.sh --create --zookeeper server-1:2181,server-2:2181,server-3:2181 --replication-factor 1 --partitions 1 --topic kafka-elk-log 

logstash 收集日志到kafka
cd /usr/local/software/logstash/logstash-6.2.4
mkdir etc
cd etc
vi logstash-input-kafka
input{
	#从控制台接收输入
	stdin{}
}
output{
	kafka{
		#消息写入的主题
		topic_id => "kafka-elk-log"
		#连接kafka集群
		bootstrap_servers => "server-1:9092,server-2:9092,server-3:9092"
		#批量写入配置
		batch_size => 5
		# logstash 导入数据编码方式
		codec => "plain"
	}
	stdout{
		#设置控制台打印数据表现形式
		codec => rubydebug
	}
}

启动logstash
# /usr/local/software/logstash/logstash-6.2.4/bin/logstash -f  /usr/local/software/logstash/logstash-6.2.4/etc/logstash-input-kafka 
在控制台输入字符

验证
登陆zookeeper客户端，查看该主题分区分布情况，然后再对应的节点查看分区数据。
kafka-run-class.sh kafka.tools.DumpLogSegments --files /opt/data/zookeeper/logs/version-2 --print-data-log

kafka-run-class.sh kafka.tools.DumpLogSegments --files /opt/data/zookeeper/logs/version-2/log.100000001 --print-data-log
/opt/data/zookeeper/logs

/usr/local/software/kafka/kafka_2.11-1.1.0/bin/kafka-console-consumer.sh --zookeeper server-1:2181 --topic kafka-elk-log --from-beginning

2018-06-01T17:23:45.762Z server-4 logstash collect logs to kafka
2018-06-01T17:23:45.700Z server-4 hello world
2018-06-01T17:38:20.716Z server-4 /opt/data/kafka-log
至此，Logstash 采集数据写入到Kafka的操作步骤完成。



Logstash从kafka消费日志
vi /usr/local/software/logstash/logstash-6.2.4/etc/logstash_out_es
input{
	kafka{
		codec => "plain"
		group_id => "kafka_elk_group"
		client_id => logstash
		topics => "kafka-elk-log"
		bootstrap_servers =>"server-1:9092,server-2:9092,server-3:9092"
		auto_offset_reset => "earliest"
		consumer_threads => 5
	}

}
output{
	elasticsearch{
		hosts => ["9.98.12.27:9200"]
		codec => "plain"
		index => "kafka_elk_log-%{+YYYY.MM.dd}"
	}
}

启动logstash
# /usr/local/software/logstash/logstash-6.2.4/bin/logstash -f  /usr/local/software/logstash/logstash-6.2.4/etc/logstash_out_es

```

##6.日志采集分析系统
```
通过Flume将日志采集到kafka集群（当然也可以选择用Logstash），然后由Logstash从kafka中拉去日志存入Elasticsearch中，最后通过Kibana展示

## Flume采集日志配置

创建一个主题
kafka-topics.sh --create --zookeeper cnwbzp1236.cn.dst.ibm.com:2181,cnwbzp0075.cn.dst.ibm.com:2181,cnwbzp0013.cn.dst.ibm.com:2181 --replication-factor 2 --partitions 3 --topic account-access-log


## Flume安装配置
在需要收集系统日志信息的机器上安装
Flume需要JAVA，如果没有安装，参考第一部分JAVA安装

下载二进制格式安装包 https://flume.apache.org/download.html
wget http://mirrors.hust.edu.cn/apache/flume/1.8.0/apache-flume-1.8.0-bin.tar.gz
mkdir -p /usr/local/software/flume
tar -zxvf apache-flume-1.8.0-bin.tar.gz -C /usr/local/software/flume

设置系统环境变量
vi /etc/profile
export FLUME_HOME=/usr/local/software/flume/apache-flume-1.8.0-bin
export PATH=$PATH:$FLUME_HOME/bin

source /etc/profile

修改配置文件
cd $FLUME_HOME/conf
cp flume-env.sh.template flume-env.sh
vi flume-env.sh
export JAVA_HOME=/usr/local/software/Java/jdk1.8.0_171

验证。在$FLUME_HOME/conf目录下有一个Flume采集数据的Source及Sink配置模板文件flume-conf.properties.template,Flume自带一个用于生成测试数据的Source，通过
为内存，接收器为Logger，即将数据以日志形式输入。运行以下命令启动Flume
flume-ng agent --conf /usr/local/software/flume/apache-flume-1.8.0-bin/conf --conf-file flume-conf.properties.template --name agent -Dflume.root.logger=INFO,console


然后创建一个文件，用于配置Flume从messages文件采集数据写入Kafkfka的Flume NG代理（access-log-agent）
vi flume-access-log-kafka.properties
access-log-agent.sources = access-log
access-log-agent.sinks = kafka
access-log-agent.channels = memory

access-log-agent.sources.access-log.type = exec
access-log-agent.sources.access-log.channels = memory
access-log-agent.sources.access-log.command = tail -f /var/log/messages
access-log-agent.sources.access-log.fileHeader = false

access-log-agent.sinks.kafka.type = org.apache.flume.sink.kafka.KafkaSink
access-log-agent.sinks.kafka.channel = memory
access-log-agent.sinks.kafka.kafka.bootstrap.servers = server-1:9092,server-2:9092,server-3:9092 
access-log-agent.sinks.kafka.kafka.topic = account-access-log
access-log-agent.sinks.kafka.serializer.class = kafka.serializer.StringEncoder
access-log-agent.sinks.kafka.producer.acks = 1
access-log-agent.sinks.kafka.custom.encoding = UTF-8


启动flume代理
flume-ng agent --conf /usr/local/software/flume/apache-flume-1.8.0-bin/conf --conf-file flume-access-log-kafka.properties --name access-log-agent -Dflume.root.logger=INFO,console

#如果是监控nginx日志 ，需要改成下面配置
access-log-agent.sources.access-log.command = tail -f /var/log/nginx/access.log
#echo '116.236.167.58 - - [29/Mar/2016:17:30:32 +0800] "POST /get-screen-data/ HTTP/1.1" 200 19939 "http://noc.cheyaoshicorp.com/1/" "Mozilla/5.0 (Android 4.3; Tablet; rv:43.0) Gecko/43.0 Firefox/43.0"' >> /var/log/nginx/access.log

消费者
kafka-console-consumer.sh --bootstrap-server server-1:9092,server-2:9092,server-3:9092 --topic account-access-log
显示flume info to kafka


Logstash拉取日志配置

vi /usr/local/software/logstash/logstash-6.2.4/etc/access_log_statis
input {
	kafka{
		type => "access"
		codec => "plain"
		group_id => "account-access-consumer"
		client_id => "account-access-consumer-1"
		topics => "account-access-log"
		bootstrap_servers => "server-1:9092,server-2:9092,server-3:9092"
		auto_offset_reset => "latest"
		consumer_threads => 5
	}
}

filter {
	if [type] == "access"{
		grok {
			 match => {"message" => ["(%{SYSLOGTIMESTAMP:timestamp} %{HOSTNAME:host_target}\s(?<service>.*):\s(?<event>.*))"]}
		}
	}

}

output {
	elasticsearch {
		hosts => ["server-4:9200"]
		codec => "plain"
		index => "account_access_log-%{+YYYY.MM.dd}"
	}

}

nginx日志拉取
match => { "message" => ["%{IPORHOST:[nginx][access][remote_ip]} - %{DATA:[nginx][access][user_name]} \[%{HTTPDATE:[nginx][access][time]}\] \"%{WORD:[nginx][access][method]} %{DATA:[nginx][access][url]} HTTP/%{NUMBER:[nginx][access][http_version]}\" %{NUMBER:[nginx][access][response_code]} %{NUMBER:[nginx][access][body_sent][bytes]} \"%{DATA:[nginx][access][referrer]}\" \"%{DATA:[nginx][access][agent]}\""] }


启动logstash
/usr/local/software/logstash/logstash-6.2.4/bin/logstash -f  /usr/local/software/logstash/logstash-6.2.4/etc/access_log_statis


验证，登陆kibana
http://server-4:5601

点击【Management】 --> [Index Patterns] --> 点击[Create Index Pattern] --> 输入[account_access_log*] 点击[Next Step] --> 选择[@timestamp] 点击[Create Index Pattern]

点击[Discover] --> 选择[account_access_log*] 可能需要选择	数据显示时间[Today]
```

