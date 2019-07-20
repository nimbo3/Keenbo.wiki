First go to `/etc/hosts` and define your nodes like this.

`192.168.1.1 master`

`192.1.1.2 slave-1`

`192.1.1.3 slave-3`

Install hadoop in all nodes like this documentation and make hbase directory in hadoop like this. `hadoop fs -mkdir /hbase`

Download HBase from [this link](https://archive.apache.org/dist/hbase/1.2.4/hbase-1.2.4-bin.tar.gz) in master.

Untar downloaded file and copy to '/var/local/hbase'. Edit the `~/.bashrc` file and add this lines.

`export HBASE_HOME=/var/local/hbase`

`export PATH=$PATH:$HBASE_HOME/bin`

Resource it. `source ~/.bashrc`

Go to `conf` directory in `HBASE_HOME` and edit hbase-site.xml and add this lines.

```
<property>
    <name>hbase.rootdir</name>
    <value>hdfs://master:9000/hbase
</property>
```
