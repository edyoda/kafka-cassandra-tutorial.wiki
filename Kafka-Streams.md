1. Download & import Kafka streams https://github.com/edyoda/kafka-cassandra-tutorial/blob/master/kafka-streams.zip
2. Create topics - streams-plaintext-input, streams-wordcount-output
3. Attach console-producer to streams-plaintext-input
4. Attach console-consumer to streams-wordcount-output
5. Run Kafka Stream Application
6. Write messages in producer
7. See word count in consumer
8. To deserilize messgae - bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic streams-wordcount-output --from-beginning --property value.deserializer=org.apache.kafka.common.serialization.LongDeserializer --property print.key=true