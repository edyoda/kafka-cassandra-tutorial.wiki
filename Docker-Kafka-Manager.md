Tool : https://github.com/yahoo/CMAK

kill the proccess running on port 9000 by using command - 
sudo kill $(sudo lsof -t -i:9000)

### Install Docker
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04


sudo docker run -it --rm --net="host" -p 9000:9000 -e ZK_HOSTS="localhost:2181" sheepkiller/kafka-manager

https://hub.docker.com/r/sheepkiller/kafka-manager
