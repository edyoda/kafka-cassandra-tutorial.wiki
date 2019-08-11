### Apache Kafka and the need for security
* Apache Kafka is an internal middle layer enabling your back-end systems to share real-time data feeds with each other through Kafka topics. 
* With a standard Kafka setup, any user or application can write any messages to any topic, as well as read data from any topics.
* As your company moves towards a shared tenancy model where multiple teams and applications use the same Kafka Cluster, or your Kafka Cluster starts on boarding some critical and confidential information, you need to implement security.

## Problems Security is solving
* Encryption of data in-flight using SSL / TLS.
* Authentication using SSL or SASL.
* Authorization using ACLs.

### Encryption (SSL)
* .
![](https://github.com/zekelabs/kafka-cassandra-tutorial/blob/master/enc-kafka.png?raw=true)

### Authentication (SSL & SASL)

![](https://github.com/zekelabs/kafka-cassandra-tutorial/blob/master/auth-auth.png?raw=true)

    - SSL Authentication
      * SSL Auth is basically leveraging a capability from SSL called two ways authentication. 
      * The idea is to also issue certificates to your clients, signed by a certificate authority, which will allow your Kafka brokers to verify the identity of the clients.

    - SASL Authentication
      * SASL stands for Simple Authorization Service Layer and trust me, the name is deceptive, things are not simple. 
      * Basically, the idea is that the authentication mechanism is separated from the Kafka protocol (which is a nice idea). 
      * It’s very popular with Big Data systems and most likely your Hadoop setup already leverages that.

    

### Authorization (ACL)
* kafka-acl --topic test --producer --authorizer-properties zookeeper.connect=localhost:2181 --add --allow-principal User:alice    




