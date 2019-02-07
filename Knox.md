# Knox and Active Directory
This page describes how to enable Knox for Active Directory. As a default, Knox is enabled for OpenLDAP demo provided with HDP which is enough for demonstration but not recommended for production.
#  Prerequisites
Make sure that Knox host can access AD directory LDAP/LDAPS tree. It is described here https://github.com/stanislawbartkowski/wikis/wiki/HDP-2.6.5-and-Active-Directory <br>
In Active Directory, create or identify a separate container for Knox users. Also, create a separate user with search permission able to scan the content of the container.
Make sure that the user can bind and read the container.
> ldapsearch -b "cn=centos,dc=fyre,dc=net"   -W  -D CN=hadoopsearch,CN=centos,DC=fyre,DC=net -H ldap://verse1/fyre.net<br>

Enable secure LDAP connection.
> ldapsearch -b "cn=centos,dc=fyre,dc=net"   -W  -D CN=hadoopsearch,CN=centos,DC=fyre,DC=net -H ldaps://verse1/fyre.net<br>

Collect all necessary data:<br>

| Information | Example
|---|--|
| Active Directory CA certificate for secure LDAP| /root/ad.cert
| AD container for Knox users | CN=centos,DC=fyre,DC=net
| AD read only account able to scan the container | CN=hadoopsearch,CN=centos,DC=fyre,DC=net
| Password | ****
| AD LDAP URL | ldap://verse1/fyre.net
## Enable Knox for AD
https://cwiki.apache.org/confluence/display/KNOX/Using+Apache+Knox+with+ActiveDirectory<br>
