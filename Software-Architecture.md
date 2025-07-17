# Server side Architecture

## Kafka RSS Source Connector

Connector supports polling multiple URLs and sending output to a single topic.
Tasks will be split evenly, e.g. for 5 URLs and 3 tasks.max there will be 3 tasks created with 2, 2 and 1 URLs each. If tasks.max is higher than provided number of URLs, only the necessary number of tasks will be created with 1 URL each.


![image](https://github.com/user-attachments/assets/7e3fa3a9-3505-4dd6-9d5e-cf02c28c20d9)


It supports podcasts too.

### Sample config: 

name=RssSourceConnectorDemo

tasks.max=2

connector.class=org.kaliy.kafka.connect.rss.RssSourceConnector

rss.urls=http://localhost:8888/feed.atom http://localhost:8888/feed.rss

topic=test_topic

## Mongo Sink Connector

Connector reads data from Apache Kafka and writes data to MongoDB. The MongoDB Connector has configuration properties that affect performance. They are as follows:
- max.batch.size: the maximum number of sink records to batch together for processing. A higher number will result in more documents being sent as part of a single bulk command. Default value is 0, which means the connector performs a single bulk write for the entire batch.
- rate.limiting.every.n: number of processed batches that trigger the rate limit. A value of 0 means no rate limiting. Default value is 0. In practice, this setting is rarely used.
- rate.limiting.timeout: how long (in milliseconds) to wait before continuing to process data once the rate limit is reached. Default value is 0. This setting is rarely used.
- tasks.max: the maximum number of tasks. Default value is 1. The specified number of tasks will only be created if the source topic has the same number of partitions.

If you don't need to guarantee the order of data changes, you can set the bulk.write.ordered setting to false so that the connector performs unordered bulk writes. The sink connector performs unordered bulk writes in parallel, which can improve performance.

In addition, when you enable unordered bulk writes and set the errors.tolerance setting to all, even if any write operation in your bulk write fails, the connector continues to perform the remaining write operations in the batch that do not return errors.

# Get all connectors
curl -i http://localhost:8083/connectors
# Get number of connectors 
curl -s http://localhost:8083/connectors | jq length
# Create a new RSS Source Connector 
curl -X POST http://localhost:8083/connectors \
     -H "Content-Type: application/json" \
     -d '{
           "name": "RssSourceConnectorDemo",
           "config": {
             "connector.class": "org.kaliy.kafka.connect.rss.RssSourceConnector",
             "tasks.max": "2",
             "rss.urls": "https://medium.com/feed/@markmanson",
             "topic": "RSS"
           }
         }'

# Create a new Mongo Sink Connector           
curl -X POST http://localhost:8083/connectors   -H "Content-Type: application/json"   -d '{
        "name": "MongoSinkConnectorDemo",
        "config": {
          "connector.class": "com.mongodb.kafka.connect.MongoSinkConnector",
          "tasks.max": "2",
          "topics": "RSS",
          "connection.uri": "your_mongo_connection_uri",
          "database": "project",
          "collection": "articles",
          "max.batch.size": "10"
        }
      }'

OR use this if you want to use additional fields in your mongo schema

curl -X PUT \
  http://localhost:8083/connectors/MongoSinkConnectorDemo/config \
  -H "Content-Type: application/json" \
  -d '{
    "connector.class": "com.mongodb.kafka.connect.MongoSinkConnector",
    "tasks.max": "2",
    "topics": "RSS",
    "connection.uri": "your_mongo_connection_uri",
    "database": "project",
    "collection": "articles",
    "max.batch.size": "10",
    "transforms": "AddSource",
    "transforms.AddSource.type": "org.apache.kafka.connect.transforms.InsertField$Value",
    "transforms.AddSource.static.field": "read",
    "transforms.AddSource.static.value": ""
  }'
         
# Inspect Kafka topic through kafkacat
docker exec kafkacat kafkacat     -b broker:29092     -t RSS     -C -o beginning

There is a consumer offset issue- there is an offset pointer for each topic - if you delete the DB collection it won't rewrite what it's already written - you need to delete and docker compose the containers - there could be a workaround with the CONSUMER_OFFSET flag in docker compose file

# Stop it first
curl -X PUT  http://localhost:8083/connectors/rss1/stop
# Reset its offsets
curl -X DELETE http://localhost:8083/connectors/rss1/offsets
# Optionally delete the connector if you prefer
curl -X DELETE http://localhost:8083/connectors/rss1

# JSON with version, commit, etc.
curl http://localhost:8083/     

# State of the connector
curl -s http://localhost:8083/connectors/rss_nyt/status | jq '.connector.state'

# Kafka Connect by Conflurnt - Single Message Transform 

# Client side architecture