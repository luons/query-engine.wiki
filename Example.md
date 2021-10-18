## MySQL

## Elasticsearch
详情请参考 [engine-demo](https://github.com/luons/query-engine/tree/main/engine-demo) 模块
* 下载安装启动[Elasticsearch 下载](https://www.elastic.co/cn/downloads/past-releases#enterprise-search)
* 创建索引
    ```
    curl -H "Content-Type: application/json" -XPUT http://localhost:9200/agent_metric_test -d '{
      "mappings": {
        "properties": {
          "@timestamp" : {
            "type" : "date",
            "format" : "yyyy-MM-dd HH:mm:ss.SSS"
          },
          "type": {
            "type": "keyword"
          },
          "ip": {
            "type": "keyword"
          },
          "port": {
            "type": "integer"
          },
          "service_type": {
            "type": "keyword"
          }
        }
      },"aliases": {
        "agent_metric_test":{}
      }
    }'
    ```
* 查询索引
    ```
    curl -XGET http://localhost:9200/agent_metric_test/_mapping
    ```
* 写入数据 [Elasticsearch 测试数据](https://github.com/luons/query-engine/tree/main/engine-demo/src/main/resources/requests)
    ```
    curl -XPOST -H 'Content-Type:application/json' 'http://localhost:9200/_bulk?pretty' --data-binary "@requests"
    ```
* 引入query-engine 模块
    ```
    <dependency>
      <groupId>io.github.luons.engine</groupId>
      <artifactId>engine-es</artifactId>
      <version>1.0.1.RELEASE</version>
    </dependency>
    ```

