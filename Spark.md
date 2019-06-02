# Spark 2.0

## Spark Session and Spark Context

> Prior Spark 2.0, Spark Context was the entry point of any spark application and used to access all spark features and needed a sparkConf which had all the cluster configs and parameters to create a Spark Context object. We could primarily create just RDDs using Spark Context and we had to create specific spark contexts for any other spark interactions. For SQL SQLContext, hive HiveContext, streaming Streaming Application. 
>
> In a nutshell, Spark session is a combination of all these different contexts. Internally, Spark session creates a new SparkContext for all the operations and also all the above-mentioned contexts can be accessed using the SparkSession object.
>
> [https://medium.com/@achilleus/spark-session-10d0d66d1d24](https://medium.com/@achilleus/spark-session-10d0d66d1d24)

