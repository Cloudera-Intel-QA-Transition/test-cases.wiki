= Test Requirement Tracking =

== WW33.1 Sync Meeting Notes ==
<div><div>1. Current requirement: (1)&nbsp;Setup build/deployment for MOB integration test, and &nbsp;(2) test org.apache.hadoop.hbase.IntegrationTestIngestMOB with ChaosMonkey (2 days)<br/></div><div>2. Weihua will discuss with OpenSource about whether we need to add other cases on WW33, and then we will discuss next step.<br/></div><div>3. Will keep sync with each other daily in WW33</div></div>
== WW33.2 Sync Meeting Notes ==

1. We have finished package build and cluster deployment for MOB integration test. Now are working on&nbsp;test org.apache.hadoop.hbase.IntegrationTestIngestMOB with ChaosMonkey.

2. Discussion meeting with OpenSource is rescheduled to WW33.3.

= Task Plan & Status Tracking =

{| border="1" cellspacing="1" cellpadding="1" style="width: 500px;"
|-
! scope="col" style="background-color: rgb(153, 204, 255);" | Task
! scope="col" style="background-color: rgb(153, 204, 255);" | Desciption/Comment
! scope="col" style="background-color: rgb(153, 204, 255);" | Owner
! scope="col" style="background-color: rgb(153, 204, 255);" | Planed Finish Date
! scope="col" style="background-color: rgb(153, 204, 255);" | Status
|-
| MOB package build
| 
MOB package build based on 11339 branch [https://github.com/JingchengDu/hbase/blob/hbase-11339/ https://github.com/JingchengDu/hbase/blob/hbase-11339/].

Create package repo on&nbsp;[http://cts-gateway.sh.intel.com/hbase_11339/ http://cts-gateway.sh.intel.com/hbase_11339/].

| Xin
| WW33.1
| Done
|-
| 
MOB package deployment

| 
HBase/MOB cluster deployment (via bigtop-0.8.0). Check-in deploy script to&nbsp;[https://sh-ssvn.sh.intel.com/ssg_repos/svn_hadoop/hadoop/hadoop/QA/IBIGTOP/bigtop_0_8_0/BRANCHES/bigtop-mob/deploy_scripts https://sh-ssvn.sh.intel.com/ssg_repos/svn_hadoop/hadoop/hadoop/QA/IBIGTOP/bigtop_0_8_0/BRANCHES/bigtop-mob/deploy_scripts].

| Xin/YaoYi/Yuyun
| WW33.1
| Done
|-
| 
ChaosMonkey rampup

| Ramp up ChaosMonkey usage and configuration methodology
| Xin/YaoYi/Yuyun
| WW33.1
| Done
|-
| 
Start real testing

| test org.apache.hadoop.hbase.IntegrationTestIngestMOB with ChaosMonkey
| Xin/YaoYi/Yuyun
| WW33.2
| In progress
|}