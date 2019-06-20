# HBase
Make sure that AD test users are prepared according to https://github.com/stanislawbartkowski/hdpactivedirectory/blob/master/README.md#ad-users-and-groups-used-for-testing.
Enable Ranger plugin for HBase.
As *hbase* user, create HBase namespace *datalake*
> su - hbase<br>
> kinit<br>
> hbase shell<br>
>> create_namespace 'datalake'<br>
# Test description
* *user2*/*dataadmin* - can create and load data into HBase table in *datalake* namespace
* *user3*/*datascience* - is allowed only to read data in *datalake* namespace, cannot modify anything
* *user1* - is denied any access to *datalake* namespace.
# Create Ranger policy 
!()[https://github.com/stanislawbartkowski/hdpactivedirectory/blob/master/img/Zrzut%20ekranu%20z%202019-06-20%2021-30-46.png]