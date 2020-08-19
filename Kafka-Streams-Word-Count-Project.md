1. Download & import Kafka streams https://github.com/edyoda/kafka-cassandra-tutorial/blob/master/word-count-kafka-streams.zip
2. Create topics - word-count-input, word-count-output
3. Attach console-producer to word-count-input -> bin/kafka-console-producer.sh --broker-list localhost:9092 --topic word-count-input
4. Attach console-consumer to word-count-output -> bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic word-count-output --from-beginning --property value.deserializer=org.apache.kafka.common.serialization.LongDeserializer --property print.key=true
5. Run Kafka Stream Application
6. Write messages in producer
7. See word count in consumer
8. To deserilize messgae - bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic word-count-output --from-beginning --property value.deserializer=org.apache.kafka.common.serialization.LongDeserializer --property print.key=true

* More API doucmentation - https://kafka.apache.org/26/documentation/streams/developer-guide/