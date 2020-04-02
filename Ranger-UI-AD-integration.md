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
```


<br>