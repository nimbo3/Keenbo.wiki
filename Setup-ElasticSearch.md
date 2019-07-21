Before make sure:
* your user is not root(you'll receive Exception)
* java is installed and `JAVA_HOME` is set(don't use OpenJDK).
* The `HOSTNAME` is set on servers(i used "master", "slave-1", "slave-2", "slave-3"). it used for node name.



We are using elasticsearch.
We had some problem with version 7 so we used version 6.6.2
for setting elastic up run bellow commands on all servers:
```
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.6.2.tar.gz
tar -xvf elasticsearch-6.6.2.tar.gz 
cd elasticsearch-6.6.2/
```
put these lines in `elasticsearch.yml` (make sure the firewall is working well):
```
node.name: ${HOSTNAME}
cluster.name: Keenbo
network.host: 0.0.0.0
discovery.zen.ping.unicast.hosts: ["master", "slave-1", "slave-2", "slave-3"]
discovery.zen.ping.unicast.hosts: ["IP_server1", "IP_server2", "slave-2", "slave-3"]
gateway.recover_after_nodes: 4
```



# Run/Close Elasticsearch


Refrences:
* [starting-elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/starting-elasticsearch.html#_running_as_a_daemon)
* [stopping-elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/stopping-elasticsearch.html)


Change working directory in ElasticSearch home.
for starting ElasticSearch run following commands:
```
./bin/elasticsearch -p /tmp/elasticsearch-pid -d
```
* -d: means running as deamen.
* -p: means save used PID on given file. it will be used for closing ElasticSearch.


for closing ElasticSearch run:
```
pkill -F /tmp/elasticsearch-pid
```
node.name: ${HOSTNAME}
cluster.name: Keenbo
network.host: 0.0.0.0
discovery.zen.ping.unicast.hosts: ["IP_server1", "IP_server2", "IP_server3", "IP_server4]
gateway.recover_after_nodes: 4
```

and run `bin/elasticsearch` to run nodes.


Note: master node will be selected automatically.