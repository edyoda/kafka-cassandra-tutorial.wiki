0. https://repo1.maven.org/maven2/org/apache/avro/avro-tools/1.8.2/
   - avro-tools-1.8.2.jar 

   - Install sbt
      - echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list
      - sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2EE0EA64E40A89B84B2DF73499E82A75642AC823
      - sudo apt-get update
      - sudo apt-get install sbt


1. Install kafka confluent
   - zookeeper
   - kafka
   - schema registry : localhost:8081
   - http://localhost:8081/subjects/AvroClicks-value/versions/2

2. Commands to create Avro
   - java -jar ../avro-tools-1.8.2.jar compile schema ClickRecordV1.avsc .