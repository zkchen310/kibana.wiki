# Elasticsearch 试验


试验主要测试ES单结点入库性能和在持续写入时随机关键词检索速度.

试验环境:
- 环境:Elasticsearch 5.11; 单结点单分片0副本; I5, 16G, 7200转1T
- 数据来源：祺迹车管eventer现网130万行日志记录为基础, 随机构造50w个sn和1w个关键词。
- 日志生成方式：
对于每条日志，内容部分从数据源中随机抽取一条，随机选择一个sn+5个关键词打tag


### 普通入库试验
一条日志构造一个document，日志内容在ES中使用string原样存储(开启压缩优化);
随机选择1个sn进行检索测试持续写入时的检索耗时。
Example:
```
{
    "sn":["SNAAAAF010000"],
    "sid":["SNAAAAF010000"],
    "term_a": ["f0a1f"],
    "term_b": ["f0a1f"],
    "tag": ["f0a2f", "f0a1f", "f02a1f"],
    "body":'[I 170110 13:17:22 base:93] [QJ][EVT] [RECV] iccid [898602B3131650613392] U2 packet:
    {"message_no": 2, "product_version": "W", "session_id": "3968853B", "params": {"type": 2}, "protocol_version": 2, "iccid": "898602B3131650613392", "firmware_version": "F", "message_type": "U", "serial": 84}'
}
```

- mapping配置:body部分原样存储不索引不分词（es默认压缩), 禁用_source, _all

```python
"mappings": {
    "evt": {
        "_source": {
            "enabled": False
        },
        "_all": {
            "enabled": False
        },
        "properties": {
            "body": {"type": "string", "index": "no",
                        "store": True},
            "sn": {"type": "keyword", "index": True},
            "sid": {"type": "keyword", "index": True},
            "term_a": {"type": "keyword",
                        "index": True},
            "term_b": {"type": "keyword",
                        "index": True},
            "tag": {"type": "keyword", "index": True},
            "t": {"type": "long"},
        },
    },
},

```

试验结果：
环境受限，试验只写入了170G(9亿条)日志,索引大小80G.

- 入库速度:

![](speed_2.png)

- 索引增长:差不多数据的1/2

![](idx_2.png)

- 随机检索耗时:

![](search_2.png)


### 合并压缩入库试验
1000条原始日志内容合并到1个document中，并且使用gzip压缩内容部分,在es中建立额外的一个索引，使用binary原样存储日志内容。
随机选择1个sn进行检索测试持续写入时的检索耗时.

Example:
```
合并前:
{
    "sn":["SNAAAAF010001"],
    "sid":["SNAAAAF010001"],
    "term_a": ["f0a1f"],
    "term_b": ["f0a1f"],
    "tag": ["f0a2f", "f0a1f", "f02a1f"],
    "body":'[I 170110 13:17:22 base:93] [QJ][EVT] [RECV] iccid [898602B3131650613392] U2 packet:
    {"message_no": 2, "product_version": "W", "session_id": "3968853B", "params": {"type": 2}, "protocol_version": 2, "iccid": "898602B3131650613392", "firmware_version": "F", "message_type": "U", "serial": 84}'
}
{
    "sn":["SNAAAAF010002"],
    "sid":["SNAAAAF010002"],
    "term_a": ["f0a1f"],
    "term_b": ["f0a1f"],
    "tag": ["f0a2f", "f0a1f", "f02a1f"],
    "body":'[I 170110 13:17:22 base:93] [QJ][EVT] [RECV] iccid [898602B3131650613392] U2 packet:
    {"message_no": 2, "product_version": "W", "session_id": "3968853B", "params": {"type": 2}, "protocol_version": 2, "iccid": "898602B3131650613392", "firmware_version": "F", "message_type": "U", "serial": 84}'
}
...


合并后:
{
    "sn":["SNAAAAF010001"],
    "sid":["SNAAAAF010001"],
    "term_a": ["f0a1f"],
    "term_b": ["f0a1f"],
    "tag": ["f0a2f", "f0a1f", "f02a1f"],
    "body":'{uuid+offset}'
}
{
    "sn":["SNAAAAF010002"],
    "sid":["SNAAAAF010002"],
    "term_a": ["f0a1f"],
    "term_b": ["f0a1f"],
    "tag": ["f0a2f", "f0a1f", "f02a1f"],
    "body":'{uuid+offset}'
}
...
{"body":"xxxxxxxxxxxxxxxxxxxxxx...{gzip base64}"} // 存入另一个索引中
```


- mapping配置:body部分binary原样存储, 禁用_source, _all
```python
# doc索引，存放内容
"mappings": {
    "evt: {
        "_source": {
            "enabled": False
        },
        "_all": {
            "enabled": False
        },
        "properties": {
            "body": {"type": "binary", "store": True,
                        "doc_values": False},
        },
    },
}

# 主索引 
"mappings": {
    "evt": {
        "_source": {
            "enabled": False
        },
        "_all": {
            "enabled": False
        },
        "properties": {
            "body": {"type": "keyword", "index": "no",
                        "doc_values": False, "store":True},
            "sn": {"type": "keyword", "index": True,
                    "doc_values": False, "index_options": "docs",
                    "store": False},
            "sid": {"type": "keyword", "index": True,
                    "doc_values": False, "index_options": "docs",
                    "store": False},
            "term_a": {"type": "keyword", "index": True,
                        "doc_values": False, "index_options": "docs",
                        "store": False},
            "term_b": {"type": "keyword", "index": True,
                        "doc_values": False, "index_options": "docs",
                        "store": False},
            "tag": {"type": "keyword", "index": True,
                    "doc_values": False, "index_options": "docs",
                    "store": False},
            "t": {"type": "long", "store": False},
            "timestamp": {"type": "long", "store": False},
        },
    },
}
```

试验结果：
试验写入了380G(21亿条,达到Lucene文档数量上限)日志,索引大小72G(主索引)+45G(副索引).
- 入库速度:

![入库速度](speed_1.png)

- 主索引增长: 基本上是数据的1/5。

![索引增长](idx_1.png)

- 总索引增长: 基本上是数据的1/3。试验前测试日志样本的压缩率差不多17.6%

![total_idx_doc](idx_doc.png)

- 随机检索耗时: 主索引在小于60G的时候大多数检索在1s内完成

![随机检索耗时](search_1.png)

### 总结
在关键词规模一定的情况下检索速度主要取决于索引文件大小，优化检索速度从缩小索引大小入手;
考虑日志存入其他系统（比如HDFS,HBASE)，ES只存储索引和获取原始数据的key可以有效提高ES的承载量.