### Need for SSL Encryption
- SSL allows the client & servers to encrypt packets.
- HTTPS stands for SSL encryption
- In kafka, we send a lot of packets, you don't want them to be encrypted.

### What is SSL?
- Based on SSL certificates
- Two ways of securing SSL
  - 1-way verification (Encrption) eg. browser-webserver
  - 2-way verification (Authentication) eg. SSL authentication
- Kafka supports both types of SSL. 

![](https://github.com/zekelabs/kafka-cassandra-tutorial/blob/master/ssl-kafka.png?raw=true)