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