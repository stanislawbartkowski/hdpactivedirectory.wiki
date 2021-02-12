# Ranger HDFS plugin
After enabling Ranger HDFS plugin, the access to HDFS file system is supervised by Ranger. There are some good practices related to it: https://hortonworks.com/blog/best-practices-in-hdfs-authorization-with-apache-ranger <br>

Cloudera CDP: https://docs.cloudera.com/cloudera-manager-ibm/7.2.3/installation/topics/cdpdc-additional-steps-ranger.html

# Test

The very important test is to verify that group privileges declared in Ranger are handed down to group members. <br>
Run the following simple test.<br>
Assume that *user2* belongs to *dataadmin* group, *user3* belongs *datascience* group and *user1* does not belong to any of these groups whatsoever. Create */apps/datalake* directory and give *dataadmin* group read/write access to the directory, *datascience* group has read-only permission, and all other groups are excluded from accessing the directory.<br>
Create HDFS */apps/directory* and make *hdfs* user owner of the directory and set permissions as *700* to make sure that Ranger security schema gets the upper hand here.
>hdfs dfs -ls /apps/
```
Found 4 items
drwx------   - hdfs     hdfs          0 2019-02-12 17:13 /apps/datalake
....
```
Verify in Ranger console that users and groups are at hand.
![alt](https://github.com/stanislawbartkowski/hdpactivedirectory/blob/master/img/Zrzut%20ekranu%20z%202019-02-12%2015-47-18.png)
Create a policy in Ranger and give the policy several minutes to set in. The policy is defined at the group level. *dataadmin* group has read/write access to the */apps/datalake* path, *datascience* group can only read the data. All other users should be denied while trying to access the path.
![alt](https://github.com/stanislawbartkowski/hdpactivedirectory/blob/master/img/Zrzut%20ekranu%20z%202019-02-12%2017-20-20.png)
Then repeat the test described here, it is expected to yield the same result.<br>
https://github.com/stanislawbartkowski/wikis/wiki/HDP-2.6.5-3.1-and-Active-Directory#test2-authorization<br>
When the test is completed, verify the Ranger/Audit panel. all denied requests are reported there.
![alt](https://github.com/stanislawbartkowski/hdpactivedirectory/blob/master/img/Zrzut%20ekranu%20z%202019-02-12%2017-33-52.png)
