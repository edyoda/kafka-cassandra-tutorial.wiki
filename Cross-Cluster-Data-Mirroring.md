* There are, however, a few scenarios in which architecture may need more than one cluster.

* In some cases, the clusters are completely separated. 
* They belong to different departments or different use cases and there is no reason to copy data from one cluster to another. 
* Sometimes, different SLAs or workloads make it difficult to tune a single cluster to serve multiple use cases. Other times, there are different security requirements.

* Copying of data between Kafka clusters mirroring. Apache Kafka’s built-in cross-cluster replicator is called **MirrorMaker**.

### Use Cases of Cross-Cluster Mirroring
* Regional and central clusters
* Redundancy (DR)
* Cloud migrations

## Multicluster Architectures

### Challenges
* High latencies
* Limited bandwidth
* Higher costs

### Hub & Spokes Architecture

![](https://github.com/zekelabs/kafka-cassandra-tutorial/blob/master/cross-kf.png?raw=true)

* Active-Active Architecture
* Active-Standby Architecture

### Kafka MirrorMaker
* Apache Kafka contains a simple tool for mirroring data between two datacenters. It is called MirrorMaker and at its core, it is a collection of consumers, which are all part of the same consumer group and read data from the set of topics you chose to replicate.

![](https://github.com/zekelabs/kafka-cassandra-tutorial/blob/master/mm-kafka.png?raw=true)

* Command
  - bin/kafka-mirror-maker --consumer.config etc/kafka/consumer.properties --producer.config etc/kafka/producer.properties --new.consumer --num.streams=2 --whitelist ".*"

### Production
* Most companies that use MirrorMaker have their own startup scripts that also include the configuration parameters they use. 
* Production deployment systems like Ansible, Puppet, Chef, and Salt are often used to automate deployment and manage the many configuration options and files.