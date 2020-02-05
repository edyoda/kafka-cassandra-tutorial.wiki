0. Zookeeper & Kafka Broker is running

1. Run Eureka Server
- Code Path - https://github.com/zekelabs/kafka-cassandra-tutorial/tree/master/micro-discovery-server
- Check here after running: http://localhost:8761/

2. Run micro-services for produces & consumer
- Code Path - https://github.com/zekelabs/kafka-cassandra-tutorial/tree/master/micro-services-kafka

3. Check for service registry here
- http://localhost:8761/

4. REST Interface to send a message using producer
- http://localhost:8085/catalog/send

5. We should see kafka consumer getting those messages