# Hive
The basic Hive URL parameters can be copied and pasted from Hive config panel, *Hive -> HiveServer2 JDBC URL*. When cluster is kerberized, the URL must be enhanced by HiveServer2 Kerberos principal name, *Hive -> Configs -> Advanced -> Advance hive-site -> hive.server2.authentication.kerberos.principal*. Finally, the URL for *beeline* command line will look like:
> beeline -u "jdbc:hive2://a1.fyre.ibm.com:2181,aa1.fyre.ibm.com:2181,hurds1.fyre.ibm.com:2181/;serviceDiscoveryMode=zooKeeper;zooKeeperNamespace=hiveserver2;principal=hive/_HOST@FYRE.NET"
# Test
> kinit user3<br>
> beeline -u "jdbc:hive2://a1.fyre.ibm.com:2181,aa1.fyre.ibm.com:2181,hurds1.fyre.ibm.com:2181/;serviceDiscoveryMode=zooKeeper;zooKeeperNamespace=hiveserver2;principal=hive/_HOST@FYRE.NET"
```
Connecting to jdbc:hive2://a1.fyre.ibm.com:2181,aa1.fyre.ibm.com:2181,hurds1.fyre.ibm.com:2181/;serviceDiscoveryMode=zooKeeper;zooKeeperNamespace=hiveserver2;principal=hive/_HOST@FYRE.NET
Connected to: Apache Hive (version 1.2.1000.2.6.5.1050-37)
Driver: Hive JDBC (version 1.2.1000.2.6.5.1050-37)
Transaction isolation: TRANSACTION_REPEATABLE_READ
Beeline version 1.2.1000.2.6.5.1050-37 by Apache Hive
0: jdbc:hive2://a1.fyre.ibm.com:2181,aa1.fyre> 
```