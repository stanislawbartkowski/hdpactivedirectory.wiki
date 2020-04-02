## Ranger UI AD authentication
https://docs.cloudera.com/HDPDocuments/HDP3/HDP-3.1.5/configuring-ranger-authe-with-unix-ldap-ad/content/ranger_ad_integration_ranger_ui_authentication.html

Ranger AD synchronization.<br>
https://github.com/stanislawbartkowski/hdpactivedirectory/wiki/Ranger

Ranger AD synchronization can be extended to Ranger Web UI. AD users already imported to Ranger can access Ranger UI using AD authentication.
## Prepare truststore for secure AD/LDAPS connection
Collect necessary data
<br>
| Data | Sample value
|----|----|
| AD certificate file name | /etc/openldap/adroot.crt
| Ranger UI truststore file name | /etc/ranger/admin/conf/ranger-admin-keystore.jks (default)
| Ranger UI truststore password | *****
| Ranger UI truststore alias | trustStoreAlias (default)
<br>
As ranger user, create truststore<br>

> keytool -import -file /etc/openldap/adroot.crt -alias trustStoreAlias -keystore /etc/ranger/admin/conf/ranger-admin-keystore.jks<br>

Verify the truststore
> keytool -list -keystore /etc/ranger/admin/conf/ranger-admin-keystore.jks<br>
```
Enter keystore password:  
Keystore type: jks
Keystore provider: SUN

Your keystore contains 1 entry

truststorealias, Apr 2, 2020, trustedCertEntry, 
Certificate fingerprint (SHA1): 67:E2:01:ED:36:1C:1F:4B:AA:2C:B5:07:D1:92:E6:5E:B3:70:ED:8E

```
Ranger->Configs->Advanced->Advanced ranger-admin-site<br>
If defaults are used, only the password should be changed.<br>

![](https://github.com/stanislawbartkowski/hdpactivedirectory/blob/master/img/Zrzut%20ekranu%20z%202020-04-02%2014-17-27.png)
## Ranger UI AD authentication
Collect necessary data
| Data | Sample value
| --- | ----
| AD URL | {{ranger_ug_ldap_url}}, default, the same URL as Ranger user/group integration
| AD Bind DN | {{ranger_ug_ldap_bind_dn}}, default, reuse the same bind user
| AD Bind Password | ***, password for AD bind user, should be provided again
| Domain Name (Only for AD) | FYRE.NET
| AD Base DN, AD/LDAP base DN to search users | CN=centos,DC=fyre,DC=net
| AD User Search Filter | default (sAMAccountName={0})

Ranger->Config->Advanced->AD settings<br>
If defaults are used, only AD Bind Password, Domain Name and AD Base DN should be updated.<br>
![](https://github.com/stanislawbartkowski/hdpactivedirectory/blob/master/img/Zrzut%20ekranu%20z%202020-04-02%2014-21-28.png)
## Troubleshooting
Browse through /var/log/ranger/admin/ xa_portal.log<br>

Increase the granularity of log produced in Ranger->Configs->Advance->Advanced admin-log4j panel to make the log more verbose.