# Setup Kafka on cluster
We will setup Kafka on cluster of 4 nodes. Maybe you heard about that Kafka must be implemented in cluster of odd nodes however there is no problem if you implement it in even nodes because: 
> For the ZooKeeper service to be active, there must be a majority of non-failing machines that can communicate with each other. To create a deployment that can tolerate the failure of F machines, you should count on deploying 2xF+1 machines. Thus, a deployment that consists of three machines can handle one failure, and a deployment of five machines can handle two failures. Note that a deployment of six machines can only handle two failures since three machines is not a majority. For this reason, ZooKeeper deployments are usually made up of an odd number of machines.

## Prerequisites
* Java 8 must be installed. `JAVA_HOME` must be set correctly.
* Zookeeper must be installed. We suppose that default port of zookeeper (2181) was set. if you changed it, use appropriate port in Kafka configurations.

## Prepare Zookeeper
