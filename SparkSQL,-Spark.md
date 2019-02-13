# SparkSQL, Thrift Server
### Configure
As Hive, Spark SQL / Thrift Server can be accessed through *beeline* command line.<br>
Identify the host where Spark2 Thrift Server is installed and the connection port (default: 10016). The *beeline* command line is to be like:
> kinit ...
> beeline -u "jdbc:hive2://aa1.fyre.ibm.com:10016/;principal=hive/_HOST@FYRE.NET;transportMode=binary;httpPath=cliservice"
```
beeline -u "jdbc:hive2://aa1.fyre.ibm.com:10016/;principal=hive/_HOST@FYRE.NET;transportMode=binary;httpPath=cliservice"
[perf@varlet1 ~]$ thr
Connecting to jdbc:hive2://aa1.fyre.ibm.com:10016/;principal=hive/_HOST@FYRE.NET;transportMode=binary;httpPath=cliservice
Connected to: Spark SQL (version 2.3.0.2.6.5.1050-37)
Driver: Hive JDBC (version 1.2.1000.2.6.5.1050-37)
Transaction isolation: TRANSACTION_REPEATABLE_READ
Beeline version 1.2.1000.2.6.5.1050-37 by Apache Hive
0: jdbc:hive2://aa1.fyre.ibm.com:10016/> show databases;
+---------------+--+
| databaseName  |
+---------------+--+
| bigsql        |
| datalake      |
| default       |
| perfdb        |
| perfte        |
+---------------+--+
5 rows selected (0,129 seconds)
```
### Ranger
Although SparkSQL is running on the top fo Hive tables, the Hive Ranger policies do not impact SparkSQL because SparkSQL is a separate SQL engine and bypasses Hive. There is no dedicated Ranger plugin for SparkSQL and the protection should be orchestrated using other means.<br>
https://hortonworks.com/blog/sparksql-ranger-llap-via-spark-thrift-server-bi-scenarios-provide-row-column-level-security-masking/ <br>
# SparkSQL shell, Spark
Spark SQL can be also launched directly without Thrift Server. Some time is needed until Spark is up and running.
> export SPARK_MAJOR_VERSION=2<br>
> kinit<br>
> spark-sql --master yarn --num-executors 2 -S<br>
```
...............
spark-sql> show databases;
bigsql
datalake
default
perfdb
perfte
```
