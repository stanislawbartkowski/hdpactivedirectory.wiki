# HBase
Make sure that AD test users are prepared according to https://github.com/stanislawbartkowski/hdpactivedirectory/blob/master/README.md#ad-users-and-groups-used-for-testing.<br>

| User | Group | Role
| -- | -- | -- |
| user1 | - | Malicious user, access blocked
| user2 | dataadmin | Data administrator, can read and modify the data
| user3 | datascience | Data consumer, can read but cannot modify the data

Enable Ranger plugin for HBase.<br>
As *hbase* user, create HBase namespace *datalake*
> su - hbase<br>
> kinit<br>
> hbase shell<br>
>> create_namespace 'datalake'<br>
# Test description
* *user2*/*dataadmin* - can create and load data into HBase any table in *datalake* namespace
* *user3*/*datascience* - is allowed only to read data in *datalake* namespace, cannot modify anything
* *user1* - is denied any access to *datalake* namespace.
# Create Ranger policy 
As _HBase table_ use _datalake:*_. The policy should be define at the groups, datascience and dataadmin, level.<br>
![](https://github.com/stanislawbartkowski/hdpactivedirectory/blob/master/img/Zrzut%20ekranu%20z%202019-06-20%2021-30-46.png)
# As user2
>hbase shell<br>
```
put 'datalake:testdata',1,'cf1:name','Hello'
put 'datalake:testdata',1,'cf1:number',1

put 'datalake:testdata',2,'cf1:name','Hello2'
put 'datalake:testdata',2,'cf1:number',2

put 'datalake:testdata',3,'cf1:name','Hello3'
put 'datalake:testdata',3,'cf1:number',3
```
> scan 'datalake:testdata'
```
ROW                                       COLUMN+CELL                                                                                                             
 1                                        column=cf1:name, timestamp=1561061404909, value=Hello                                                                   
 1                                        column=cf1:number, timestamp=1561061417353, value=1                                                                     
 2                                        column=cf1:name, timestamp=1561061498304, value=Hello2                                                                  
 2                                        column=cf1:number, timestamp=1561061498347, value=2                                                                     
 3                                        column=cf1:name, timestamp=1561061498419, value=Hello3                                                                  
 3                                        column=cf1:number, timestamp=1561061500005, value=3                                                                     
3 row(s)
Took 0.8145 seconds               
```
# As user3
>hbase shell<br>
> scan 'datalake:testdata'
```
ROW                                       COLUMN+CELL                                                                                                             
 1                                        column=cf1:name, timestamp=1561061404909, value=Hello                                                                   
 1                                        column=cf1:number, timestamp=1561061417353, value=1                                                                     
 2                                        column=cf1:name, timestamp=1561061498304, value=Hello2                                                                  
 2                                        column=cf1:number, timestamp=1561061498347, value=2                                                                     
 3                                        column=cf1:name, timestamp=1561061498419, value=Hello3                                                                  
 3                                        column=cf1:number, timestamp=1561061500005, value=3                                                                     
3 row(s)
Took 0.8145 seconds               
```
Try to modify data
> put 'datalake:testdata',3,'cf1:number',3
```
ERROR: org.apache.hadoop.hbase.security.AccessDeniedException: Insufficient permissions for user ‘user3@FYRE.NET',action: put, tableName:datalake:testdata, family:cf1, column: number
```
Try to disable table
>  disable 'datalake:testdata'
```
ERROR: org.apache.hadoop.hbase.security.AccessDeniedException: Insufficient permissions for user 'user3@FYRE.NET' (action=create)
```
Try to create another table
> create 'datalake:mytable','cf1'
```
ERROR: org.apache.hadoop.hbase.security.AccessDeniedException: Insufficient permissions for user 'user3@FYRE.NET' (action=create)
```
# As user1
> hbase shell<br>
> scan 'datalake:testdata'
```
ROW                                       COLUMN+CELL                                                                                                             

ERROR: org.apache.hadoop.hbase.security.AccessDeniedException: Insufficient permissions for user ‘user1@FYRE.NET',action: scannerOpen, tableName:datalake:testdata, family:cf1.
```
# HBase REST API
## Problem
There is a mistake in HDP 3.1. HBase REST API does not impersonate users, all activities are executed as *hbase* user. It means that any user having access to the HBase REST API server has full privileges in HBase regardless of any security settings. The fix is to replace *hbase-rest* jar delivered with the standard HDP payloads with the latest *hbase-rest* version. The test was conducted using *rel/2.2.0* GitHub version.<br>

> git clone https://github.com/apache/hbase.git -b branch-2.0<br>
> cd hbase<br>
> mvn package -DskipTests<br>

(as root user)<br>

> cd /usr/hdp/3.1.0.0-78/hbase/lib<br>

(archive existing *hbase-test* jar file)<br>

> mkdir arch<br>
> mv mv hbase-rest-2.0.2.3.1.0.0-78.jar arch/<br>
> unlink hbase-rest.jar<br>

(assuming */home/hbase/hbase* as cloned Git repository)

> ln -s  /home/hbase/hbase/hbase-rest/target/hbase-rest-2.0.6-SNAPSHOT.jar hbase-rest.jar<br>

