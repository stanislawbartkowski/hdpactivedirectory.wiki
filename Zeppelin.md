# Zeppelin
Zeppelin is web based tool allowing interactive data analysis. As a default, users and passwords are declared as plain text in *shiro.ini* configuration. Ambari console -> Zeppelin -> Configs -> Advanced zeppelin-shiro-ini
# Prerequisites for non-secure AD/LDAP
Make sure that LDAP connection to AD is operating. <br>
https://github.com/stanislawbartkowski/hdpactivedirectory/wiki/Knox#prerequisites-for-active-directoryldap-authentication<br>
Collect all necessary data

| Information | Shiro configuration key | Example
|----|----|----|
| Active Directory CA certificate for secure LDAP | | /root/ad.cert
| AD container for user | activeDirectoryRealm.searchBase | CN=centos,DC=fyre,DC=net
| AD/LDAP URL | activeDirectoryRealm.url | ldap://verse1.fyre.net
| AD container for groups and mapping | activeDirectoryRealm.groupRolesMap |  "CN=centos,DC=fyre,DC=net":"admin"
| AD read-only bind account to scan users and groups container | activeDirectoryRealm.systemUsername | CN=hadoopsearch,CN=centos,DC=fyre,DC=net
| AD read-only bind account password | activeDirectoryRealm.systemPassword | *****
# Configure Zeppelin for AD authentication
Prepare *shiro.ini* configuration data
```
# authentication settings
activeDirectoryRealm = org.apache.zeppelin.realm.ActiveDirectoryGroupRealm 
activeDirectoryRealm.url = ldap://verse1.fyre.net
activeDirectoryRealm.searchBase = CN=centos,DC=fyre,DC=net
activeDirectoryRealm.groupRolesMap = "CN=centos,DC=fyre,DC=net":"admin"

activeDirectoryRealm.systemUsername=CN=hadoopsearch,CN=centos,DC=fyre,DC=net
activeDirectoryRealm.systemPassword=******


# general settings
sessionManager = org.apache.shiro.web.session.mgt.DefaultWebSessionManager
cacheManager = org.apache.shiro.cache.MemoryConstrainedCacheManager
securityManager.cacheManager = $cacheManager
securityManager.sessionManager = $sessionManager
securityManager.sessionManager.globalSessionTimeout = 86400000

shiro.loginUrl = /api/login
```
Remove the existing content of [users] and [main] section. Copy and paste settings into [main] section. Restart Knox.

