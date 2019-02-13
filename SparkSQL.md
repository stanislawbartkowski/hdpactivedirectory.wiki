# Spark SQL
As Hive, SparkSQL can be accessed through *beeline* command line.<br>
Identify the host where Spark Thrift2 Server is installed and the connection port (default: 10016). The *beeline* command line is to be like:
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
# Ranger
