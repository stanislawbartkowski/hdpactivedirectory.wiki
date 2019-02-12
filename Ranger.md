# Ranger
Ranger is a service which provides uniformed security management for Hadoop cluster. It is recommended to enable Ranger framework and to have a single security control center.
# Enable Ranger for Active Directory
## Prerequisites
https://docs.hortonworks.com/HDPDocuments/HDP2/HDP-2.6.5/bk_security/content/configuring_ranger_authentication.html<br>
Make sure that LDAP/LDAPS connection to AD is working. More details:<br>
https://github.com/stanislawbartkowski/hdpactivedirectory/wiki/Knox#prerequisites-for-active-directoryldap-authentication<br>
On Ranger host, verify that */etc/ranger-usersync/2.6.5.1050-37/0/.ugsync.jceks.crc* fike can be read by *ranger* user. If not, run the command:
> chown ranger:ranger /etc/ranger-usersync/2.6.5.1050-37/0/.ugsync.jceks.crc<br>

Collect data

| Configuration label | Description | Example
| -- | -- | -- |
| LDAP/AD URL | AD/LDAP URL |  ldap://verse1.fyre.net
| Bind User | DN of AD read-only user able to scan to AD directory tree.| CN=hadoopsearch,CN=centos,DC=fyre,DC=net
| Bind User Password | Password | ****
| Username Attribute | AD/LDAP name attribute | sAMAccountName
| User Object Class | AD/LDAP user object class | person
| User Search Base | Container for users, allows to limit the range of users searched | CN=centos,DC=fyre,DC=net
| Group Member Attribute | AD/LDAP member attribute, attribute contains a list of users belonging to the group | member
| Group Object Class | AD/LDAP group object class | group
| Group Search Base | AD container for groups | CN=centos,DC=fyre,DC=net
## Configure Ranger for AD
### Ranger->Configs->Ranger User Info->Common Configs
Switch on "Enable User Sync"<br>
"Sync Source", select LDAP/AD<br>
Fill in all information required.
![alt](https://github.com/stanislawbartkowski/hdpactivedirectory/blob/master/img/Zrzut%20ekranu%20z%202019-02-12%2015-24-34.png)
### Ranger->Configs->Ranger User Info->User configs
Switch on "Group User Map Sync" and "Enable User Search"<br>
Fill in all information required.
![alt](https://github.com/stanislawbartkowski/hdpactivedirectory/blob/master/img/Zrzut%20ekranu%20z%202019-02-12%2015-27-26.png)
### Ranger->Configs->Ranger User Info->Group Configs
Switch on "Enable Group Sync" and "Enable Group Search First". <br>
Fill in all information requested.
![alt](https://github.com/stanislawbartkowski/hdpactivedirectory/blob/master/img/Zrzut%20ekranu%20z%202019-02-12%2015-20-17.png)
## 

