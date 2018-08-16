카프카에서 Producer가 Consumer에게 메세지를 보낼 때 기본적으로 key값이 null로 설정되어 있다
이럴 때 기본 설정에서 key 사용을 true로 변경 한 다음에 key값을 같이 추가해주면 사용 가능하다.

```shell
$KAFKA_HOME/bin/kafka-console-producer.sh \
  --broker-list localhost:9092 \
  --topic my-topic \
  --property "parse.key=true" \
  --property "key.separator=:"
key1:value1
key2:value2
key3:value3
```
[참고링크 : SENDING KEY VALUE MESSAGES WITH THE KAFKA CONSOLE PRODUCER](http://bigdatums.net/2017/05/21/send-key-value-messages-kafka-console-producer/)