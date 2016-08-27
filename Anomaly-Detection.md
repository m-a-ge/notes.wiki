TO DO:
* http://datascience.stackexchange.com/questions/6547/open-source-anomaly-detection-in-python
* https://anomaly.io/anomaly-detection-twitter-r/

Anomaly is any deviation from normal pattern

There are a lot of anomalies.

## How to detect real time anomalies
The following algorithm is suite for monitoring system

1. Learn normal behaviour of your data<br/>
Every signal has a normal behaviour and we have to learn it<br/>
At any point in time your model should return a range of expected values for the metric with some probability<br/>
Understand and classify data distribution - you need **classification algorithm**<br/>
You have to be adaptive since patterns could change, but you adapt learning rate or accelerating it<br/>
Exponential forgetting
2. Score<br/>
Determine type of anomaly and its significance or importance<br/>
How long have the anomaly been present? - duration based scoring probability model<br/>
How significant is deviation from normal pattern?<br/>
3. Grouping anomalies - creating a graph of relationships<br/>
Determine if there is correlation between other anomalies metrics in your monitoring system

## Tools
* [Apache Kafka](http://kafka.apache.org/) - even queue processor
* [Elasticsearch](https://www.elastic.co/products/elasticsearch)
* [Apache Have](http://hive.apache.org/) - daily analytics jobs
* Cassandra - real time storage

## Conference talks
* Dr Ira Cohen - Discovering real time anomalies in large scale time series signals - https://www.youtube.com/watch?v=SrOM2z6h_RQ <br/>
http://stackoverflow.com/questions/33801034/real-time-anomaly-detection