* In kafka-run-class.sh
  JMX settings
  KAFKA_JMX_OPTS="-Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.authenticate=false 
  -Dcom.sun.management.jmxremote.ssl=false -Djava.net.preferIPv4Stack=true"

* In kafka-server-start.sh
  export JMX_PORT=${JMX_PORT:-9999}

* Run zookeeper & kafka-server followed by kafka-manager
* For multiple brokers, have these in different files
