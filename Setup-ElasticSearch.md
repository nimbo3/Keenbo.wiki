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
gateway.recover_after_nodes: 4
```

and run `bin/elasticsearch` to run nodes.



Note: do not run `bin/elasticsearch` with root user(you'll receive Exceptions).

Note: make sure `JAVA_HOME` is set.

Note: do not use OpenJDK

Note: master node will be selected automatically.

Note: check HOSTNAME of servers be set correctly.

