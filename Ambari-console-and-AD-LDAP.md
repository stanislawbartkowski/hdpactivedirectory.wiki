# Introduction

The Ambari console can be easily integrated with AD/LDAP, OpenLDAP or any other LDAP database. It is described in detail here:<br>
https://docs.hortonworks.com/HDPDocuments/HDP3/HDP-3.1.0/ambari-authentication-ldap-ad/content/setting_up_ldap_user_authentication.html
Below I describe several practical steps on how to accomplish it.

# Prepare LDAP server

How to prepare and set up a Docker version of OpenLDAP is described here:<br>
https://github.com/stanislawbartkowski/wikis/wiki/Centos---Kerberos---LDAP#install-openldap-host-with-ldaps-enabled

# Non-secure connection with OpenLDAP

Collect all necessary information:
| aaa |
| :-: 
