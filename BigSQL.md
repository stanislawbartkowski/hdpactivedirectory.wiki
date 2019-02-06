# BigSQL and Active Directory
As a default, only Linux local user can connect to BigSQL. After cluster Kerberization, several steps should be undertaken to allow also AD user to connect. 
https://www.ibm.com/support/knowledgecenter/en/SSCRJT_5.0.4/com.ibm.swg.im.bigsql.doc/doc/bi_admin_biga_enable_authentication.html
# Verify that PAM is enabled.
BigSQL -> Configs -> Advanced bigsql-users-env
![alt](https://github.com/stanislawbartkowski/hdpactivedirectory/blob/master/img/Zrzut%20ekranu%20z%202019-02-06%2014-52-55.png)
If not, activate and restart BigSQL
