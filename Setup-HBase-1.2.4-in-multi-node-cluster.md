### Prerequisites

First go to `/etc/hosts` and define your nodes like this.

```
192.168.1.1 master
192.168.1.2 slave-1
192.168.1.3 slave-2
```

Install hadoop in all nodes like [this documentation](https://github.com/nimbo3/Keenbo/wiki/Setup-Hadoop-2.7.7-in-multi-node-cluster) and make hbase directory in hadoop like this. `hadoop fs -mkdir /hbase`. Install zookeeper in at least master following [this link](https://github.com/nimbo3/Keenbo/wiki/Setup-Zookeeper-on-cluster).

### Download

Download HBase from [this link](https://archive.apache.org/dist/hbase/1.2.4/hbase-1.2.4-bin.tar.gz) in master.

Untar downloaded file and copy to '/var/local/hbase'.

### Add to environment variables

Edit the `~/.bashrc` file and add this lines.

```bash
export HBASE_HOME=/var/local/hbase
export PATH=$PATH:$HBASE_HOME/bin
```

Resource it. `source ~/.bashrc`

### Configure

Go to `conf` directory in `HBASE_HOME` and edit hbase-site.xml and add this lines in `<configuration>`.

```xml
<property>
    <name>hbase.rootdir</name>
    <value>hdfs://master:9000/hbase</value>
</property>

<property>
    <name>hbase.cluster.distributed</name>
    <value>true</value>
</property>

<property>
    <name>hbase.zookeeper.quorum</name>
    <value>master</value>
</property>
```

Then go to `hbase-env.sh` and do this. Change value of `JAVA_HOME` to your java home directory. Change `HBASE_MANAGES_ZK` to `false`. And if your ssh is on a port different from 22 add this: 
```bash
export HBASE_SSH_OPTS="-p 2222"
```

Edit the `regionservers` file and add your slaves like this:

```
slave-1
slave-2
```

Propagate this changes in all slave servers with `scp` command. And then start hbase in `master` by `start-hbase.sh`.

Good lock. :)