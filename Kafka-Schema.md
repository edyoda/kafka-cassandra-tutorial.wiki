0. https://repo1.maven.org/maven2/org/apache/avro/avro-tools/1.8.2/
   - avro-tools-1.8.2.jar 

   - Install sbt linux
      - echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list
      - sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2EE0EA64E40A89B84B2DF73499E82A75642AC823
      - sudo apt-get update
      - sudo apt-get install sbt

   - Install sbt for Windows
      - https://www.scala-sbt.org/1.x/docs/Installing-sbt-on-Windows.html 
      - click on msi installer 


1. Install kafka confluent
   - zookeeper
   - kafka
   - schema registry : localhost:8081
   - http://localhost:8081/subjects/AvroClicks-value/versions/2

2. Commands to create Avro
   - java -jar ../avro-tools-1.8.2.jar compile schema ClickRecordV1.avsc .

3. Complete Flow
   - Download Kafka-Schema.zip - https://github.com/edyoda/kafka-cassandra-tutorial/blob/master/Kafka-Schema.zip
   - Put avro-tools in base dir of Kafka-Schema
   - For ConsumerV1, execute 'java -jar ../avro-tools-1.8.2.jar compile schema ClickRecordV1.avsc .'
   - This creates the ser-der file Clickrecord.java
   - change avro version from 1.8.1 to 1.8.2 in built.sbt
   - sbt run, this registers the schema with the schema server
   - And, subscribes to the topic
   - Similary, run producerv1/v2 & consumerv2

<img src="https://github.com/edyoda/kafka-cassandra-tutorial/blob/master/Kafka%20Schema.jpg">