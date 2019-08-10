kill the proccess running on port 9000 by using command - 
sudo kill $(sudo lsof -t -i:9000)

docker run -it --rm --net="host" -p 9000:9000 -e ZK_HOSTS="localhost:2181" sheepkiller/kafka-manager

Credits @gpta.abhay@gmail.com
