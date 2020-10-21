# Atlas and LDAP/AS

Enabling Atlas for LDAP/AP authentication is simple and straightforward.

https://docs.cloudera.com/HDPDocuments/HDP3/HDP-3.1.5/installing-atlas/content/authentication_settings.html


## Atlas and LDAP

Below are practical step for OpenLDAP and non-secure LDAP

Collect necessary information
| Parameter | Description | Sample value
| -------- | ----------- | ----------- |
| atlas.authentication.method.ldap.url | URL to access OpenLDAP | (non-secure) ldap://thinkde:389 
| atlas.authentication.method.ldap.userDNpattern | Pattern to create LDAP DN using user login name | uid={0},ou=users,dc=sb,dc=com
| atlas.authentication.method.ldap.groupSearchBase | Search base for groups | ou=groups,dc=sb,dc=com |
| atlas.authentication.method.ldap.groupRoleAttribute | Attribute to get groups name | cn
| atlas.authentication.method.ldap.base.dn | LDAP search base | dc=sb,dc=com
| atlas.authentication.method.ldap.bind.dn | Bind,proxy user, good practice to have read-only user here | uid=proxy,ou=users,dc=sb,dc=com
| atlas.authentication.method.ldap.bind.password | Password for bind user | secret
| atlas.authentication.method.ldap.referral | | ignore
| atlas.authentication.method.ldap.user.searchfilter |  | (uid={0})
| atlas.authentication.method.ldap.default.role | | ROLE_USER 



