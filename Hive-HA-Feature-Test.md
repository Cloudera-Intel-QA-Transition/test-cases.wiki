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
* Metastore service is highly available
* the back database is highly available


# Test Cases
| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |
# Related Document

