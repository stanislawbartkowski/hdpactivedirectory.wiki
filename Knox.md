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

| Information | Knox configuration key | Example
|---|--|--|
| Active Directory CA certificate for secure LDAP| | /root/ad.cert
| AD container for Knox users | main.ldapRealm.contextFactory.url | CN=centos,DC=fyre,DC=net
| AD read only account able to scan the container | ain.ldapRealm.contextFactory.systemUsername | CN=hadoopsearch,CN=centos,DC=fyre,DC=net
| Password | main.ldapRealm.contextFactory.systemPassword | ****
| AD LDAP URL | main.ldapRealm.searchBase | ldap://verse1/fyre.net
## Enable Knox for non-secure AD LDAP
### Configure
https://cwiki.apache.org/confluence/display/KNOX/Using+Apache+Knox+with+ActiveDirectory<br>Let's start with "Sample 3". This configuration allows AD user in *CN=centos,DC=fyre,DC=net* container to authenticate using over npn-secure LDAP connection.
Prepare *provider* configuration.
```XML
 <provider>
      <role>authentication</role>
      <name>ShiroProvider</name>
      <enabled>true</enabled>
      <param name="main.ldapRealm" value="org.apache.hadoop.gateway.shirorealm.KnoxLdapRealm"/>
      <param name="main.ldapContextFactory" value="org.apache.hadoop.gateway.shirorealm.KnoxLdapContextFactory"/>
      <param name="main.ldapRealm.contextFactory"  value="$ldapContextFactory"/>

      <param name="main.ldapRealm.contextFactory.url"  value="ldap://verse1.fyre.net"/>
      <param name="main.ldapRealm.contextFactory.systemUsername"  value="CN=hadoopsearch,CN=centos,DC=fyre,DC=net"/>
      <param name="main.ldapRealm.contextFactory.systemPassword" value="*******"/>

      <param name="main.ldapRealm.searchBase" value="CN=centos,DC=fyre,DC=net"/>
      <param name="main.ldapRealm.userSearchAttributeName" value="sAMAccountName"/>
      <param name="main.ldapRealm.userObjectClass" value="person"/>

      <param name="urls./**" value="authcBasic"/>
    </provider>
```
Prepare, copy and paste the configuration into Ambari -> Knox -> Advanced topology. Replace existing *provider* definition valid for Demo OpenLDAP. Restart Knox.
### Test 
Test the configuration using command line. 
> knoxcli.sh system-user-auth-test --cluster default 
```
System LDAP Bind successful.
```
> knoxcli.sh user-auth-test --u user1 --cluster default 
```
Password: 
LDAP authentication successful!
```
## Troubleshooting
Run knoxcli.sh command with --d parameters. It produces more versbose output.
> knoxcli.sh system-user-auth-test --cluster default --d<br>

Also, browse through Knox diagnostic log file.
> ll -ltr  /var/log/knox/
## Knox and secure LDAP AD connection
https://docs.hortonworks.com/HDPDocuments/HDP2/HDP-2.6.5/bk_security/content/setting_up_ldap_authentication.html<br>
Import AD CA into JVM keystore. Important: this command should be executed on the host where Knox is installed, not the Ambari server host.
> keytool -import -trustcacerts --file /root/ad.cert  -keystore /var/lib/knox/data-2.6.5.1050-37/security/keystores/gateway.jks<br>

Replace JVM **--keystore** parameter with file path appropriate to your environment.<br> In Knox configuration panel replace *ldap* with *ldaps* and restart Knox servive.
```
      <param name="main.ldapRealm.contextFactory.url"  value="ldaps://verse1.fyre.net"/>
```
Test Knox again.
> knoxcli.sh system-user-auth-test --cluster default<br>
> knoxcli.sh user-auth-test --u user1 --cluster default 
# Enable Knox AD membership.
So far, only user authentication is enabled. Next step is to allow authorization, assign user to the groups. Before that, several additional information should be collected.

| Information | Knox configuration key | Example
|---|--|--|
| AD container for users | main.ldapRealm.userSearchBase | CN=centos,DC=fyre,DC=net
| AD container for groups, could be the same or different as for users | main.ldapRealm.groupSearchBase | CN=centos,DC=fyre,DC=net
| Pattern to extract user name from user DN | main.ldapRealm.memberAttributeValueTemplate | CN={0},CN=centos,DC=fyre,DC=net

Prepare, copy and paste configuration parametr to enable group membership. The parameters should be added to `<provider>` definition in "Advanced topology" tab.

```
<param name ="main.ldapGroupContextFactory" value="org.apache.hadoop.gateway.shirorealm.KnoxLdapContextFactory" />
<param name="main.ldapRealm.memberAttributeValueTemplate" value="CN={0},CN=centos,DC=fyre,DC=net"/>
<param name="main.ldapRealm.authorizationEnabled" value="true"/>

<param name="main.ldapRealm.userSearchBase" value="CN=centos,DC=fyre,DC=net"/>
<param name="main.ldapRealm.groupSearchBase" value="CN=centos,DC=fyre,DC=net"/>
<param name="main.ldapRealm.groupObjectClass" value="group"/>
<param name="main.ldapRealm.groupIdAttribute" value="sAMAccountName"/>
<param name="main.ldapRealm.memberAttribute" value="member"/>
```
Several explanations.<br>

*main.ldapRealm.memberAttributeValueTemplate* can be deduced from AD account properties.
 ![alt](https://github.com/stanislawbartkowski/hdpactivedirectory/blob/master/img/Zrzut%20ekranu%20z%202019-02-07%2020-07-16.png)
DN for *user1* account is *CN=User1,CN=centos,DC=fyre,DC=net*. So the template to extract the user name is *CN={0},CN=centos,DC=fyre,DC=net*<br>

*main.ldapRealm.memberAttribute* is the LDAP attribute in AD group property where group members are stored.
![alt](https://github.com/stanislawbartkowski/hdpactivedirectory/blob/master/img/Zrzut%20ekranu%20z%202019-02-07%2020-12-15.png)

Save the configuration and restart Knox. Run the test (mark --g option).
> knoxcli.sh user-auth-test --u user1 --cluster default --g
```
Password: 
LDAP authentication successful!
user1 is a member of: centosgroup
```
## LDAP search password encryption
No one is happy seeing a password as plain text. The solution is to encrypt the password in keystore.<br>
https://community.hortonworks.com/content/supportkb/151104/how-to-encrypt-the-ldap-password-in-a-knox-topolog.html<br>
**Lesson learned**: Password encryption is not recognized by knoxli.sh command line. After that, any attempt to test the user authentication ends up with the error message as below. There is no way to bypass it. Nevertheless, user/password authentication in any Knox enabled services is working whatsoever.
```
Unable to set property 'contextFactory.systemPassword' with value [S{ALIAS=ldapbinddnpassword}] on object of type org.apache.hadoop.gateway.shirorealm.KnoxLdapRealm.  If 'S{ALIAS=ldapbinddnpassword}' is a reference to another (previously defined) object, prefix it with '$' to indicate that the referenced object should be used as the actual value.  For example, $S{ALIAS=ldapbinddnpassword}
```
The first thing to do is to import the password into Knox secure store. The password alias here is *ldapbinddnpassword*
> knoxcli.sh create-alias ldapbinddnpassword --cluster default  --value xxxxxxxx<br>
```
ldapbinddnpassword has been successfully created.

```
Verify that alias is enlisted in keystore.
> knoxcli.sh list-alias --cluster default<br>
```
Listing aliases for: default
ldapbinddnpassword
encryptquerystring

2 items.
```
In Knox configuration panel, replace plain password with the alias and restart Knox
```XML
<param>
        <name>main.ldapRealm.contextFactory.systemPassword</name>
        <value>${ALIAS=ldapbinddnpassword}</value>
</param>
```
# Secure access to Knox services
Access to the services can be restricted in Knox. As a default, all users and hosts can access service. "Can access" here means only not to be rejected by Knox itself. Beyond Knox, the service is still guarded by security means appropriate to the service requested. Knox is only the first line of defense.
The access to Knox service can be restricted by modifying Authorization Provider section.<br>
https://docs.hortonworks.com/HDPDocuments/HDP2/HDP-2.6.5/bk_security/content/setting_up_authorization_provider.html<br>
As a default, the provider is defined as:
```XML
  <provider>
    <role>authorization</role>
    <name>AclsAuthz</name>
    <enabled>true</enabled>
  </provider>
```
Default configuration does not impose any restriction. To limit the access, a more specific parameter should be added.
```XML
   <param>
       <name>$service_Name.acl</name>
      <value>$cluster_users;$groups_field;IP_field</value>
   </param>
```
For WebHDFS the *$service_Name.acl* should be *webhdfs.acl*. The *value* format is *user;group;hostname or IP*, it specifies the list of users, groups and/or hosts allowed to request WebHDFS service through Knox. It is only yes/no permission, Authorized or Not Authorized.
Example:
```XML
  <provider>
    <role>authorization</role>
    <name>AclsAuthz</name>
    <enabled>true</enabled>

   <param>
     <name>webhdfs.acl</name>
     <value>*;dataadmin,datascience;*</value>
   </param>

  </provider>
```
Only users belonging to *dataadmin* or *datascience* groups can request the access to WebHDFS via Knox proxy. All other requestors are rejected at the gate.
