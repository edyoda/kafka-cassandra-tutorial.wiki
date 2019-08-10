* There are, however, a few scenarios in which architecture may need more than one cluster.

* In some cases, the clusters are completely separated. 
* They belong to different departments or different use cases and there is no reason to copy data from one cluster to another. 
* Sometimes, different SLAs or workloads make it difficult to tune a single cluster to serve multiple use cases. Other times, there are different security requirements.

* Copying of data between Kafka clusters mirroring. Apache Kafka’s built-in cross-cluster replicator is called **MirrorMaker**.

### Use Cases of Cross-Cluster Mirroring
* Regional and central clusters
* 