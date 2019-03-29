# Intro
This page describes how to use HDP Kafka broker after AD/Kerberos enablement. When HDP is Kerberized, not only AD/Kerberos authentication is enabled but also Kafka ACL authorization is enabled.<br>
More details:<br>
https://docs.hortonworks.com/HDPDocuments/HDP2/HDP-2.6.5/bk_security/content/configuring_kafka_for_kerberos_using_ambari.html<br>

# Superuser
As a default, the superuser is *kafka* and all administrative works should be done on the node where Kafka broker is installed.