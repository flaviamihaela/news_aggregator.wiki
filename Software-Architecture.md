# Server side Architecture

Kafka RSS Source Connector

Connector supports polling multiple URLs and sending output to a single topic.
Tasks will be split evenly, e.g. for 5 URLs and 3 tasks.max there will be 3 tasks created with 2, 2 and 1 URLs each. If tasks.max is higher than provided number of URLs, only the necessary number of tasks will be created with 1 URL each.

<html>
<body>
<!--StartFragment-->
Name | Description | Type | Default Value | Importance
-- | -- | -- | -- | --
rss.urls | RSS or Atom feed URLs | string |   | high
topic | Topic to write to | string |   | high
sleep.seconds | Time in seconds that connector will wait until querying feed again | int | 60 | medium

<!--EndFragment-->
</body>
</html>

It supports podcasts too.

Sample config: 
name=RssSourceConnectorDemo
tasks.max=2
connector.class=org.kaliy.kafka.connect.rss.RssSourceConnector
rss.urls=http://localhost:8888/feed.atom http://localhost:8888/feed.rss
topic=test_topic

# Client side architecture