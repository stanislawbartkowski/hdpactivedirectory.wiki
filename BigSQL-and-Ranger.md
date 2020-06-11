## Enabling
Integrating BigSQL with Ranger is easy and straightforward. Follow the instruction under the link.

https://www.ibm.com/support/knowledgecenter/SSCRJT_6.0.0/com.ibm.swg.im.bigsql.doc/doc/admin_nav_ranger.html

Keep in mind, that BigSQL security bypasses Hive security. So if the user access is restricted in BigSQL but not in Hive, the user can still access sensitive data through Hive SQL engine. In Hadoop, the security policy should be consistent across all cluster.

After successful installation, the BigSQL Ranger panel should be visible.
![](https://github.com/stanislawbartkowski/hdpactivedirectory/blob/master/img/Zrzut%20ekranu%20z%202020-06-11%2011-33-04.png)

## Test
### Test scenario
Follow the pattern https://github.com/stanislawbartkowski/hdpactivedirectory#ad-users-and-groups-used-for-testing.
| User | Group | Description |
| -- | -- | -- |
| user1 | (no group) | malicious user, access forbidden
| user2 | dataadmin | full access, can create and update tables
| user3 | datascience | read-only access, SELECT

### Create test database
As *bigsql user* (BigSQL administrator) create schema testdb. BigSQL allows a single database only, so the BigSQL schema maps to Hive database.
> db2 connect to bigsql user bigsql<br>
> db2 create schema testdb
```
DB20000I  The SQL command completed successfully.
```
### Create an appropriate policy in Ranger UI
Malicious user *user1* does not belong to any group, therefore is not covered by this policy setting.
![](https://github.com/stanislawbartkowski/hdpactivedirectory/blob/master/img/Zrzut%20ekranu%20z%202020-06-11%2011-55-11.png)