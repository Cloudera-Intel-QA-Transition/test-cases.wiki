# Introduction
Apache Hive is a client side library providing a table like abstraction on top of the data in HDFS for data processing. Hive jobs are converted into a MR plan which is then submitted to the Hadoop cluster for execution.

As a widely-used data analytic toolkit, Hive is required to provide secure and reliable service when deployed in enterprise data center. This test effort is to investigate and verify the **High Availability** feature of Hive Service in CDH 5.2 release.

# Feature Overview
The Hive table definitions and mapping to the data are stored in a metastore. Metastore constitutes of
* the meta store service which provides the interface to Hive
* the database to store the data definitions and mappings to the data

There're 3 deployment models for Hive service:
* embedded metastore
* local metastore
* remote metastore

Actually, only __remote metastore__ is widely used for real-world deployment, and which is also the only supported option in CDH. Apparently, below are required to accomplish High Availability for Hive:
* HDFS is highly available
* Metastore service is highly available
* the back database is highly available

The database high availability could be achieved by deploying a reliable database product such as MariaDB. Cloudera Manager provides options to use customer's existent Database during installing CDH cluster.  As Database high availability is not in the scope of this task, we will just verify metastore HA with the built-in database provided by Cloudera Manager.

The community committed some metastore fix ([HIVE-1696](https://issues.apache.org/jira/browse/HIVE-1696), [HIVE-2467](https://issues.apache.org/jira/browse/HIVE-2467), and [HIVE-3255](https://issues.apache.org/jira/browse/HIVE-3255)) to support metastore HA in secure environment. We need to verify that:
* these fix is there in CDH build ([CDH 5.2 nightly](http://nightly.cloudera.com/cdh5))
* the CM ([latest release: 5.1.1](https://www.cloudera.com/content/support/en/downloads/cloudera_manager/cm-5-1-1.html)) is enabled to support Hive HA configuration
* Hive HA works as expected for all designed test scenarios.

# General Test Steps
We'll conduct the test cases after using CM to deploy CDH cluster, the rough steps will be ([CM doc](http://www.cloudera.com/content/cloudera-content/cloudera-docs/CM5/latest/Cloudera-Manager-Installation-Guide/cm5ig_intro_to_cm_install.html)):

1. Install CM with embedded postgre database
2. Add cluster nodes in CM web UI
3. Configure multiple metastore services for Hive
4. deploy the cluster
5. Run some Hive scripts to create some initial tables
6. Enable HDFS HA, and update Hive Metastore ([CDH doc](http://www.cloudera.com/content/cloudera-content/cloudera-docs/CDH5/latest/CDH5-High-Availability-Guide/cdh5hag_hdfs_ha_cdh_components_config.html))
7. Run tests to verify Hive HA works as expected
8. Enable Kerberos for CDH cluster
9. Run tests to verify Hiva HA works as expected

# Functional Tests
Below test cases are mostly conducted manually, and should be verified in both **Kerberos mode** and **Simple security mode**.

| Case#  | Description | Result  | Comment |
| --- | --- | --- | --- |
| 1  |<ul><li>Run a hive/hcat query</li><li>kill a metastore</li><li>query still succeeds</li></ul> |  |  |
| 2  |<ul><li>Run a hive/hcat query</li><li>cut network link between hive client and metastore</li><li>query still succeeds</li></ul>     |   |  |
| 3  |<ul><li>Run a hive/hcat query</li><li>cut network link between metastore and database</li><li>query still succeeds</li></ul>   | |  |
| 4  | <ul><li>Run a hive/hcat query</li><li>kill the active namenode</li><li>query still succeeds</li></ul>   | |  |
| 5  | <ul><li>Run a hive/hcat query</li><li>cut network link between hive client and Namenode</li><li>query still succeeds</li></ul>   | |  |
| 6  | <ul><li>Create a hive table</li><li>kill a metastore</li><li>hcat still could access the table</li></ul>   | |  |
| 7  | <ul><li>Create a hive table</li><li>cut network link between hive client and metastore</li><li>hcat  to drop this table</li><li>hive cannot access the table</li></ul>   | |  |
| 8  | <ul><li>Create a hive table</li><li>kill a metastore</li><li>cut network link between metastore and database</li><li>hcat to alter the table</li><li>hive could access the table</li></ul>   | |  |

* we can simply use 'iptables" tool to cut network link

# Automatic Tests
If possible ,We should also design fully automatic test framework and integrate above test cases. 

# Related Document
[Apache Hive](http://hive.apache.org)

[Blog](http://www.thecloudavenue.com/2013/11/differentWaysOfConfiguringHiveMetastore.html)
