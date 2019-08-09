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

- SSL in Kafka works encrypting data between brokers & clients.
- Kafka client will trust the certificate of kafka broker & securely exchange encrypted data.

### Steps involved in setting up
- setup a certificate authority 
- setup a broker certificate 
- Sign a broker certificate 
- Key##  store for kafka broker
## - Trust store for kafka client
## - Reboot Kafka broker with SSL mode
## - Test setup using SSL producer & SSL consumer

### Create a CA
- Most of the organization already have CA
- Let's create one for here
- Creating the central component
- Command to create a certificate 
  - openssl req -new -newkey rsa:4096 -days 365 -x509 -subj "/CN=Kafka-Security-CA" -keyout ca-key -out ca-cert -nodes
  - results a private key & certificate
  
### Setting up SSL in Kafka
- Configure keystore & truststore for kafka brokers
- Command to create keystore 
  - keytool -genkey -keyalg RSA -alias selfsigned -keystore keystore.jks -storepass password -validity 360 -keysize 2048
- Command to see keystore
  - keytool -list -v -keystore keystore.jks

