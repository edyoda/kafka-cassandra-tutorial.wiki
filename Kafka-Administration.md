1. Topic Creation # kafka-topics.sh --zookeeper zoo1.example.com:2181/kafka-cluster --create
--topic my-topic --replication-factor 2 --partitions 8

2. Increasing Partitions # kafka-topics.sh --zookeeper zoo1.example.com:2181/kafka-cluster
--alter --topic my-topic --partitions 16

3. Deleting Partitions # kafka-topics.sh --zookeeper zoo1.example.com:2181/kafka-cluster
--delete --topic my-topic

4. Listing all topics # kafka-topics.sh --zookeeper zoo1.example.com:2181/kafka-cluster
--list

5. Describe Topic Details # kafka-topics.sh --zookeeper zoo1.example.com:2181/kafka-cluster --describe

6. Under-replicated partitions # kafka-topics.sh --zookeeper zoo1.example.com:2181/kafka-cluster
--describe --under-replicated-partitions

7. Overriding Topic Configuration Defaults #kafka-configs.sh --zookeeper zoo1.example.com:2181/kafka-cluster
--alter --entity-type topics --entity-name <topic name>
--add-config <key>=<value>[,<key>=<value>...]

8. Listing all brokers
 ./bin/zookeeper-shell.sh localhost:2181 <<< "ls /brokers/ids"

9. Show all consumer groups 
  bin/kafka-consumer-groups.sh  --list --bootstrap-server localhost:9092

10. Reading logs
https://thehoard.blog/how-kafkas-storage-internals-work-3a29b02e026
bin/kafka-run-class.sh kafka.tools.DumpLogSegments --deep-iteration --print-data-log --files /tmp/kafka-logs/friday-0/00000000000000000000.log


* cleanup.policy If set to compact , the messages in this topic will be discarded such that only the most recent message with a given key is retained (log compacted).
* compression.type The compression type used by the broker when writing message batches for this topic to disk. Current values are gzip , snappy , and lz4 .
* delete.retention.ms How long, in milliseconds, deleted tombstones will be retained for this topic. 