# KNOX UI
In this article, I'm presenting how to configure Knox to access the Hadoop UIs using Knox gateway. The Knox gateway service allows public access to internal Hadoop services UI deployed in a private network.

# YARN UI
YARN UI is not enabled out of the box. <br>
Discover the hostname and port number for YARN UI. For instance: mdp1.sb.com:8088<br>

Knox->Configs->Advanced topology. Enter the YARNUI service declaration in the *default.xml* template defined there.
```
<service>
    <role>YARNUI</role>
    <url>http://mdp1.sb.com:8088</url>
</service>
```
Restart Knox.<br>
Open URL: https://<Knox host>:8443/gateway/default/yarn/
# Authentication
The authentication mechanism depends on authentication provider specification. <br>
More information how to integrate Knox with LDAP/AD or SPNEGO authentication: https://github.com/stanislawbartkowski/hdpactivedirectory/wiki/Knox
<br>
As a default, the Demo LDAP demo is configured. Make sure that Demo LDAP is started: Knox->Actions->Start Demo LDAP. Use credentials defined in *Knox->Configs->Advanced users-ldif*. For instances: guest/guest-password
# Use ssh tunnelling to open YARN UI through Knox
SSH tunnelling allows access to YARN UI using *localhost* hostname. It is useful if cluster is protected by Kerbereros and the personal desktop does not have access to AD KDC. 
## Configure and test ssh  tunelling
Example command:
> ssh -i credentials.ppk root@164.123.18.49 -L 127.0.0.1:8443:10.58.32.12:8443 -vvv<br>
Make sure that local desktop can connect to Knox secure port and handshaking is enabled.
> openssl s_client -connect localhost:8443<br>


