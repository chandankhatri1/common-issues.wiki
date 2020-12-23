**_Start zookeeper_**

**D:\Kafka\kafka_2.13-2.6.0\bin\windows**>zookeeper-server-start.bat D:\Kafka\kafka_2.13-2.6.0\config\zookeeper.properties

_**Bootstrap kafka server**_

D:\Kafka\kafka_2.13-2.6.0\bin\windows>kafka-server-start.bat D:\Kafka\kafka_2.13-2.6.0\config\server.properties

_**Create Topic**_

D:\Kafka\kafka_2.13-2.6.0\bin\windows>kafka-topics.bat --create --topic streams-plaintext-input --bootstrap-server localhost:9092

_**Console producer**_

kafka-console-producer.bat --bootstrap-server localhost:9092 --topic streams-plaintext-input

_**Console consumer**_
kafka-console-consumer.bat --bootstrap-server localhost:9092 --topic streams-plaintext-output --from-beginning

**Describe topic**

D:\Kafka\kafka_2.13-2.6.0\bin\windows>kafka-topics.bat --bootstrap-server localhost:9092 --topic first_topic --describe