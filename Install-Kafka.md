this page is a step by step to install kafka for messaging system

### verify java
make sure you already install java.

### download kafka
* download kafka source (https://www.apache.org/dyn/closer.cgi?path=/kafka/2.0.0/kafka_2.11-2.0.0.tgz)
* extract source & change directory to kafka directory
```
$ tar -xzf kafka_2.11-2.0.0.tgz
$ cd kafka_2.11-2.0.0
``` 

### start zookepeer server
open new terminal and run / type
```
$ ./bin/zookeeper-server-start.sh config/zookeeper.properties
```

### start kafka server
open different new terminal, go to kafka folder and run / type
```
$ ./bin/kafka-server-start.sh config/server.properties
```

## Test the producer & consumer 

### create topic 
open different new terminal, go to kafka folder and run / type
```
$ ./bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test
```
### run consumer
open different new terminal, go to kafka folder and run / type
``` 
$ ./bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test 
```
### run producers
open different new terminal, go to kafka folder and run / type
```
$ ./bin/kafka-console-producer.sh --broker-list localhost:9092 --topic test
```
type something in the new line in the consumer screen 
```
> test one
> test two
```

open the consumers terminal and the results will be 
```
test one
test two
```

try to type something in your producer terminal, it will show in your consumer terminal

### run consumer message from beginning
lets try to retrieve all message from beginning in the topic `test`
open different new terminal, go to kafka folder and runt / type 
the syntax is the same in the consumer but added `--from-beginning`
``` 
$ ./bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test --from-beginning
```

### run consumer with specific offset message
you can get message in specified offset just add `--offset <offset>` 
in case we want to retrieve message from offset 1 (in kafka, offset start from 0)
``` 
$ ./bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test --offset 1 --partition 0
```

cheers,
hope you like it. 