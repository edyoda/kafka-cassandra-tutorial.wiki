1. Install Curl 
   - sudo apt-get install curl
2. Install Docker Compose
   - https://www.digitalocean.com/community/tutorials/how-to-install-docker-compose-on-ubuntu-18-04
3. YML for multiple zookeeper - multiple kafka server
   - https://github.com/zekelabs/kafka-cassandra-tutorial/blob/master/zk-multiple-kafka-multiple.yml
4. Start docker-compose 
   - sudo docker-compose -f zk-multiple-kafka-multiple.yml up
5. Stop docker-compose
   - sudo docker-compose -f zk-multiple-kafka-multiple.yml stop
