Benefits of Kafka Streams
* Kafka Streams is elastic, highly scalable and fault-tolerant, offering a processing latency that is on a millisecond level. it works exactly in the same manner whether it runs in a container, VM , cloud, or on premises.  All three platforms (Linux, Mac, Windows) are supported.

* And as a technology breakthrough in the computing world, Kafka is also known as the first streams processing library in the world that provides “exactly once” capability. This means the ability to execute a read-process-write cycle exactly one time, neither missing any input messages, nor producing duplicate output messages.

* Kafka Streams is also a non-batch (non-buffering) system, meaning that it processes its streams one record at a time, yet it supports stateless, stateful or windowed operations on data.

* The stream processing code inside the Kafka Streams becomes part of your application, and takes care of all interactions with a Kafka cluster. Hence the stream processing does not execute on Kafka brokers. From your point of view, Kafka Streams is just another JAR that you are adding to your application, and your application platform directly defines the available processing power.

* You can see Kafka as the system for organized management of your data streams, and Kafka Streams as the means to do computational transformations on the data, relieving you from the worries of the internal interactions with the Kafka cluster. This simplification of Kafka interactions allows you to adapt Kafka to a wide variety of use cases, especially extending its use to the low end of the spectrum.