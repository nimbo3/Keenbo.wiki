We are using elasticsearch.
We had some problem with version 7 so we used version 6.6.2
for setting elastic up run:
```
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.6.2.tar.gz
tar -xvf elasticsearch-6.6.2.tar.gz 
cd elasticsearch-6.6.2/
```
put these lines in _elasticsearch.yml_(make sure the firewall is working well):
```
node.name: ${HOSTNAME}
cluster.name: Keenbo
network.host: 0.0.0.0
discovery.zen.ping.unicast.hosts: ["master", "slave-1", "slave-2", "slave-3"]
gateway.recover_after_nodes: 4
```

make sure JAVA_HOME is set.
and you're not using OpenJDK