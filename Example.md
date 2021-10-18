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
* 查询索引是否创建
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
* 配置ES Client 并设置 Bean
    ```
    @Configuration
    public class EsClientConfig {
    
        @Value("${spring.es.url:http://localhost:9200}")
        private String esUrl;
    
        @Value("${spring.es.user:user}")
        private String esUser;
    
        @Value("${spring.es.password:pwd}")
        private String esPwd;
    
        @Bean
        public EsClient esClient() {
            return EsClientFactory.builder()
                    .baseUrl(esUrl)
                    .authorizationProvider(new AuthorizationProvider() {
                        @Override
                        public String getAuthorization() {
                            String auth = new String(Base64.encodeBase64((esUser + ":" + esPwd).getBytes()));
                            return "Basic " + auth;
                        }
    
                        @Override
                        public boolean refreshToken() {
                            return false;
                        }
                    }).build().newEsClientV2();
        }
    }

    @Bean
    public AbstractCube EsBaseCube() {
        String tableName = "agent_metric_test";
        AbstractCube cube =
                new EsCube(tableName)
                        .dimension(new Dimension("ip", new Column("ip", "ip")))
                        .dimension(new Dimension("port", "port"))
                        .dimension(new Dimension("@timestamp", new Column("@timestamp", "timestamp")))
                        .measure(new Measure("bytes_received_sum", new Column[]{new Column("mysql.status.global.bytes_received", "bytes_received", "sum")}))
                        .measure(new Measure("bytes_sent_avg", new Column[]{new Column("mysql.status.global.bytes_sent", "bytes_sent", "avg")}))
                        .measure(new Measure("com_delete_max", new Column[]{new Column("mysql.status.global.com_delete", "com_delete", "max")}))
                        .measure(new Measure("com_insert_min", new Column[]{new Column("mysql.status.global.com_insert", "com_insert", "min")}));
        CubeRegistry.registry(tableName.toUpperCase(), cube);
        cube.setCubeName("ES");
        return cube;
    }
    ```
* 配置Controller
    ```
    @RequestMapping("/{indexName}/cube")
    public ResponseWrapper<List<?>> queryEsByCube(@PathVariable String indexName, @RequestBody Query query) {
        String cubeKey = indexName.toUpperCase();
        AbstractCube cube = CubeRegistry.get(cubeKey);
        if (Objects.isNull(cube)) {
            throw CommonException.asException(ResultEnum.BLANK, "数据源");
        }
        return ResponseWrapper.success(EsUtils.flatMap(cube.query(query)));
    }
    ```
* 测试访问
    ```
    curl -XPOST -H 'Content-Type: application/json' 'http://localhost:8080/es/query/agent_metric_test/cube' -d '{
        "fields": ["@timestamp","ip","mysql.status.global.innodb_data_read"],
        "filterGroup": {
            "connector": "AND",
            "filterList": [{
                "name": "ip",
                "operator": "EQ",
                "value": "10.10.10.1"
            }]
        },
        "orders":["@timestamp"]
    }'
    ```
* 开启你的 query-engine 之旅
[简易语法](https://github.com/luons/query-engine/wiki/Engine-Grammar)