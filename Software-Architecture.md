# Server side Architecture

Kafka RSS Source Connector

Connector supports polling multiple URLs and sending output to a single topic.
Tasks will be split evenly, e.g. for 5 URLs and 3 tasks.max there will be 3 tasks created with 2, 2 and 1 URLs each. If tasks.max is higher than provided number of URLs, only the necessary number of tasks will be created with 1 URL each.


![image](https://github.com/user-attachments/assets/7e3fa3a9-3505-4dd6-9d5e-cf02c28c20d9)


It supports podcasts too.

Sample config: 

name=RssSourceConnectorDemo

tasks.max=2

connector.class=org.kaliy.kafka.connect.rss.RssSourceConnector

rss.urls=http://localhost:8888/feed.atom http://localhost:8888/feed.rss

topic=test_topic

# Client side architecture