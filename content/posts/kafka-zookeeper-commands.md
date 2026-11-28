---
title: "Kafka 与 ZooKeeper 运维命令速查"
date: 2026-11-26T22:00:00+08:00
draft: false
ShowLastMod: false
description: "Kafka 与 ZooKeeper 日常运维命令：启停、Topic 管理、生产消费验证、消费组与 offset 重置、ZK 四字命令，附常见故障排查。"
summary: "Kafka 集群日常巡检和排障用的命令，按操作场景整理。"
categories: ["知识库"]
tags: ["Kafka", "ZooKeeper", "运维"]
keywords: ["Kafka", "ZooKeeper", "消费组", "offset", "运维"]
---

这篇是日常运维 Kafka 集群时要用的命令。命令都在 `bin/` 目录下，下面省略前缀。

## 一、启停

### ZooKeeper

```bash
bin/zkServer.sh start
bin/zkServer.sh status      # standalone / leader / follower
bin/zkServer.sh stop
bin/zkServer.sh restart
```

### Kafka

```bash
# 前台启动，日志打屏，Ctrl+C 停
bin/kafka-server-start.sh config/server.properties

# 后台启动（两种都行）
bin/kafka-server-start.sh -daemon config/server.properties
nohup bin/kafka-server-start.sh config/server.properties 1>/dev/null 2>&1 &

# 停止
bin/kafka-server-stop.sh
```

> `kafka-server-stop.sh` 是按进程名匹配杀的，如果环境里有多个 Kafka 实例，用之前先 `ps -ef | grep kafka` 确认一下，不然可能杀错。

## 二、Topic 管理

```bash
# 创建（新版，用 bootstrap-server）
bin/kafka-topics.sh --create --bootstrap-server host:9092 \
  --replication-factor 1 --partitions 3 --topic test

# 创建（旧版走 ZK，已废弃但老集群还能用）
bin/kafka-topics.sh --create --zookeeper localhost:2181 \
  --replication-factor 1 --partitions 1 --topic test

# 列表
bin/kafka-topics.sh --list --bootstrap-server host:9092

# 详情（分区、副本、ISR）
bin/kafka-topics.sh --describe --bootstrap-server host:9092 --topic test

# 删除
bin/kafka-topics.sh --delete --bootstrap-server host:9092 --topic test

# 扩容分区（只能增不能减）
bin/kafka-topics.sh --alter --bootstrap-server host:9092 \
  --topic test --partitions 6
```

`--describe` 的输出里要看 **ISR**：

```
Topic: test  Partition: 0  Leader: 0  Replicas: 0  Isr: 0
```

如果 `Isr` 里的数量少于 `Replicas`，说明有副本没同步上，通常是某台 broker 挂了或者网络有问题。

### 彻底删除

老版本光执行 `--delete` 可能只是打个删除标记，要真正清掉得进 ZK：

```bash
bin/zkCli.sh
  rmr /brokers/topics/test
  rmr /admin/delete_topics/test
```

前提是 broker 配置里 `delete.topic.enable=true`。

## 三、生产与消费验证

排查问题第一步永远是：能不能发、能不能收。

```bash
# 控制台生产（回车发一条）
bin/kafka-console-producer.sh --broker-list host:9092 --topic test

# 从最早开始消费
bin/kafka-console-consumer.sh --bootstrap-server host:9092 \
  --topic test --from-beginning

# 只看新消息
bin/kafka-console-consumer.sh --bootstrap-server host:9092 --topic test

# 连 key 一起打印
bin/kafka-console-consumer.sh --bootstrap-server host:9092 --topic test \
  --from-beginning --property print.key=true --property key.separator='|'
```

`--from-beginning` 只是消费时不带 group（或者用随机 group）从头读，**不会影响已有消费组的 offset**，可以放心用来验证。

## 四、消费组与积压

```bash
# 消费组列表
bin/kafka-consumer-groups.sh --bootstrap-server host:9092 --list

# 某个组的消费进度
bin/kafka-consumer-groups.sh --bootstrap-server host:9092 \
  --describe --group your-group
```

输出里三列最关键：

| 列 | 含义 |
|---|---|
| `CURRENT-OFFSET` | 已消费到的位置 |
| `LOG-END-OFFSET` | 最新消息的位置 |
| `LAG` | 还差多少没消费 |

**LAG 持续增长 = 消费能力不足。** 要么消费者挂了，要么下游太慢。先看这个组下面有几个 CONSUMER-ID 在分区，再看消费端日志。

### 重置 offset

```bash
bin/kafka-consumer-groups.sh --bootstrap-server host:9092 \
  --group your-group --topic test \
  --reset-offsets --to-earliest --execute
```

可选目标：

```
--to-earliest      回到最早
--to-latest        跳到最新
--to-offset 100    指定位置
--shift-by -100    往前退 100 条
```

**必须加 `--execute`**，不加只是预览。而且**必须先停掉所有消费者**，否则会报 `Assignments can only be reset if the group is inactive`。

### 删除消费组

```bash
bin/kafka-consumer-groups.sh --bootstrap-server host:9092 \
  --delete --group your-group
```

## 五、ZooKeeper 常用

```bash
bin/zkCli.sh -server 127.0.0.1:2181
```

```
ls /                        看根节点
ls /brokers/topics          所有 topic 的 znode
get /controller             当前 controller 是哪台 broker
get /brokers/ids/0          broker 0 的注册信息
rmr /path                   递归删除
stat /path                  节点状态
quit                        退出
```

### 四字命令

不用进客户端，直接查，排障时特别快：

```bash
echo ruok | nc 127.0.0.1 2181     # 存活检查，返回 imok
echo stat | nc 127.0.0.1 2181     # 状态、连接数
echo mntr | nc 127.0.0.1 2181     # 监控指标
echo srvr | nc 127.0.0.1 2181     # 服务器信息
echo cons | nc 127.0.0.1 2181     # 所有客户端连接
echo conf | nc 127.0.0.1 2181     # 当前配置
```

`mntr` 里的 `zk_avg_latency`、`zk_outstanding_requests` 是判断 ZK 健不健康的两个关键指标。

## 六、常见故障对照

| 现象 | 排查方向 |
|---|---|
| `TopicAuthorizationException` | 动态鉴权没给这个用户授权 |
| 消费组 LAG 一直涨 | 消费者挂了 / 下游太慢 / 分区数与实例数不匹配 |
| 启动报 `Address already in use` | 上个进程没退干净，`jps` 找到后 kill |
| broker 起不来，ZK 连不上 | 先 `zkServer.sh status`，再看 `zookeeper.connect` |
| 磁盘满 | 看 `log.dirs` 分区，调 `log.retention.hours` |
| 副本不同步 | `--describe` 看 ISR，检查对应 broker |

### 分区数和消费者的关系

一个分区同一时刻只能被同一个消费组里的一个消费者消费。所以：

- 消费者数 **小于** 分区数 → 有的消费者闲着没分配到分区
- 消费者数 **大于** 分区数 → 多出来的消费者完全空转

**最合理的是消费者数 = 分区数。** 扩消费者之前先扩分区，否则加机器也没用。

## 七、几个容易被忽略的点

**1. 改分区数会改变 key 的路由。** 如果生产端按 key 发消息、消费端依赖同一 key 落在同一分区来保证顺序，扩分区会让这个保证失效。

**2. `--from-beginning` 和重置 offset 是两回事。** 前者只影响当前这次临时消费，后者是改消费组的账本。

**3. 别在生产用 `--delete` 之后就不管了。** 老版本可能只是标记，数据和 ZK 节点都还在。

**4. 看积压不要只看总量。** 每个分区的 LAG 要看，可能某个分区特别热，其他都正常。
