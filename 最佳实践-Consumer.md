## 通用准则

* 消费代码要做到**幂等**，因为在某些极端情况下，同一条消息在同一个consumerGroup中会被多次消费




### 传统的mvc应用
有两种方式可以注入Topic和ConsumerGroup

#### 基于注解

一种是直接在bean中定义Topic和ConsumerGroup，通过spring的@Value注解注入配置，并重写父类的getter方法，：

```

@Component
...

@Value(value = "${fiat.mq.consumerId.process}")
private String consumerGroup;

@Value(value = "${fiat.mq.topic.process}")
private String topic;

@Override
public String getConsumerGroup() {
   return consumerGroup;
}

@Override
public String getTopic() {
   return topic;
}
```

#### 基于配置文件

另一种是在spring配置文件中定义对应Consumer对应Bean的Property：


```
<bean id="loanWorkFlowMessageSubscriber" class="com.hummer.biz.ons.subscriber.LoanWorkFlowMessageSubscriber">
        <property name="topic" value="${fiat.mq.topic.process}"/>
        <property name="consumerGroup" value="${fiat.mq.consumerId.process}"/>
</bean>
```


