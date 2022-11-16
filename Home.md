Welcome to the AWS_Tutorials wiki!

mysql> DESCRIBE logs;
+--------------------+--------------+------+-----+---------+-------+
| Field              | Type         | Null | Key | Default | Extra |
+--------------------+--------------+------+-----+---------+-------+
| eventVersion       | varchar(10)  | YES  |     | NULL    |       |
| userIdentity       | text         | YES  |     | NULL    |       |
| eventTime          | varchar(24)  | YES  |     | NULL    |       |
| eventSource        | varchar(80)  | YES  | MUL | NULL    |       |
| eventName          | varchar(80)  | YES  | MUL | NULL    |       |
| awsRegion          | varchar(20)  | YES  |     | NULL    |       |
| sourceIPAddress    | varchar(40)  | YES  |     | NULL    |       |
| userAgent          | text         | YES  |     | NULL    |       |
| errorCode          | varchar(80)  | YES  | MUL | NULL    |       |
| errorMessage       | longtext     | YES  |     | NULL    |       |
| requestParameters  | json         | YES  |     | NULL    |       |
| responseElements   | json         | YES  |     | NULL    |       |
| requestID          | varchar(100) | YES  | MUL | NULL    |       |
| eventID            | varchar(80)  | YES  |     | NULL    |       |
| eventType          | varchar(24)  | YES  | MUL | NULL    |       |
| recipientAccountId | varchar(12)  | YES  |     | NULL    |       |
+--------------------+--------------+------+-----+---------+-------+
16 rows in set (0.02 sec)


mysql> SELECT COUNT(*) FROM logs;
+----------+
| COUNT(*) |
+----------+
|  2286417 |
+----------+
1 row in set (4.48 sec)

mysql> SELECT COUNT(*), eventSource FROM logs GROUP BY eventSource;

+----------+--------------------------------------+
| COUNT(*) | eventSource                          |
+----------+--------------------------------------+
|       10 | a4b.amazonaws.com                    |
|       41 | access-analyzer.amazonaws.com        |
|       35 | acm-pca.amazonaws.com                |
|     1919 | acm.amazonaws.com                    |
|      266 | amazonmq.amazonaws.com               |
|       52 | amplify.amazonaws.com                |
|    11521 | apigateway.amazonaws.com             |
|        2 | appconfig.amazonaws.com              |
|       90 | appmesh.amazonaws.com                |
|       71 | appstream.amazonaws.com              |
|       55 | appsync.amazonaws.com                |
|      424 | athena.amazonaws.com                 |
|     3136 | autoscaling.amazonaws.com            |
|      418 | batch.amazonaws.com                  |
|        2 | billingconsole.amazonaws.com         |
|       52 | budgets.amazonaws.com                |
|        2 | ce.amazonaws.com                     |
|        8 | chime.amazonaws.com                  |
|      166 | cloud9.amazonaws.com                 |
|      532 | clouddirectory.amazonaws.com         |
|     5181 | cloudformation.amazonaws.com         |
|     2349 | cloudfront.amazonaws.com             |
|      778 | cloudhsm.amazonaws.com               |
|      497 | cloudsearch.amazonaws.com            |
|    12620 | cloudtrail.amazonaws.com             |
|      588 | codebuild.amazonaws.com              |
|      208 | codecommit.amazonaws.com             |
|      608 | codedeploy.amazonaws.com             |
|        1 | codeguru-profiler.amazonaws.com      |
|        1 | codeguru-reviewer.amazonaws.com      |
|      388 | codepipeline.amazonaws.com           |
|        1 | codestar-connections.amazonaws.com   |
|        3 | codestar-notifications.amazonaws.com |
|      325 | codestar.amazonaws.com               |
|       25 | cognito-identity.amazonaws.com       |
|       34 | cognito-idp.amazonaws.com            |
|       98 | cognito-sync.amazonaws.com           |
|      848 | comprehend.amazonaws.com             |
|     8973 | config.amazonaws.com                 |
|        2 | cur.amazonaws.com                    |
|        2 | dataexchange.amazonaws.com           |
|      137 | datapipeline.amazonaws.com           |
|      433 | datasync.amazonaws.com               |
|      467 | dax.amazonaws.com                    |
|        2 | detective.amazonaws.com              |
|       93 | devicefarm.amazonaws.com             |
|     1498 | directconnect.amazonaws.com          |
|      203 | discovery.amazonaws.com              |
|       50 | dlm.amazonaws.com                    |
|     1120 | dms.amazonaws.com                    |
|      362 | ds.amazonaws.com                     |
|     1172 | dynamodb.amazonaws.com               |
|  1685625 | ec2.amazonaws.com                    |
|     1215 | ecr.amazonaws.com                    |
|     2732 | ecs.amazonaws.com                    |
|       81 | eks.amazonaws.com                    |
|        2 | elastic-inference.amazonaws.com      |
|     8522 | elasticache.amazonaws.com            |
|     1357 | elasticbeanstalk.amazonaws.com       |
|     2505 | elasticfilesystem.amazonaws.com      |
|    10093 | elasticloadbalancing.amazonaws.com   |
|     2582 | elasticmapreduce.amazonaws.com       |
|      251 | elastictranscoder.amazonaws.com      |
|     1922 | es.amazonaws.com                     |
|      934 | events.amazonaws.com                 |
|      653 | firehose.amazonaws.com               |
|      320 | fms.amazonaws.com                    |
|        6 | forecast.amazonaws.com               |
|        1 | frauddetector.amazonaws.com          |
|      113 | fsx.amazonaws.com                    |
|     1250 | gamelift.amazonaws.com               |
|      400 | glacier.amazonaws.com                |
|        7 | globalaccelerator.amazonaws.com      |
|     1176 | glue.amazonaws.com                   |
|      888 | greengrass.amazonaws.com             |
|        5 | groundstation.amazonaws.com          |
|     1199 | guardduty.amazonaws.com              |
|      335 | health.amazonaws.com                 |
|   128426 | iam.amazonaws.com                    |
|        6 | imagebuilder.amazonaws.com           |
|      784 | inspector.amazonaws.com              |
|     2164 | iot.amazonaws.com                    |
|        5 | iot1click.amazonaws.com              |
|      460 | iotanalytics.amazonaws.com           |
|        1 | iotsecuredtunneling.amazonaws.com    |
|        5 | iotsitewise.amazonaws.com            |
|        1 | iotthingsgraph.amazonaws.com         |
|      105 | kafka.amazonaws.com                  |
|      567 | kinesis.amazonaws.com                |
|      223 | kinesisanalytics.amazonaws.com       |
|      120 | kinesisvideo.amazonaws.com           |
|     5039 | kms.amazonaws.com                    |
|        3 | lakeformation.amazonaws.com          |
|    18359 | lambda.amazonaws.com                 |
|       64 | lex.amazonaws.com                    |
|      106 | license-manager.amazonaws.com        |
|     2284 | lightsail.amazonaws.com              |
|    10561 | logs.amazonaws.com                   |
|        9 | macie2.amazonaws.com                 |
|        2 | managedblockchain.amazonaws.com      |
|      204 | mediaconnect.amazonaws.com           |
|      618 | mediaconvert.amazonaws.com           |
|      572 | medialive.amazonaws.com              |
|      252 | mediapackage.amazonaws.com           |
|      177 | mediastore.amazonaws.com             |
|       92 | mediatailor.amazonaws.com            |
|      204 | migrationhub.amazonaws.com           |
|     3223 | monitoring.amazonaws.com             |
|      200 | mturk-requester.amazonaws.com        |
|       49 | opsworks-cm.amazonaws.com            |
|     1070 | opsworks.amazonaws.com               |
|      674 | organizations.amazonaws.com          |
|        2 | outposts.amazonaws.com               |
|       11 | personalize.amazonaws.com            |
|       50 | pinpoint.amazonaws.com               |
|      311 | polly.amazonaws.com                  |
|        2 | qldb.amazonaws.com                   |
|       75 | ram.amazonaws.com                    |
|    27523 | rds.amazonaws.com                    |
|     9862 | redshift.amazonaws.com               |
|      141 | rekognition.amazonaws.com            |
|       27 | resource-groups.amazonaws.com        |
|      305 | robomaker.amazonaws.com              |
|     1507 | route53.amazonaws.com                |
|      507 | route53domains.amazonaws.com         |
|      154 | route53resolver.amazonaws.com        |
|   132425 | s3.amazonaws.com                     |
|     1940 | sagemaker.amazonaws.com              |
|        3 | savingsplans.amazonaws.com           |
|        2 | schemas.amazonaws.com                |
|       51 | sdb.amazonaws.com                    |
|      462 | secretsmanager.amazonaws.com         |
|      725 | securityhub.amazonaws.com            |
|      158 | serverlessrepo.amazonaws.com         |
|      591 | servicecatalog.amazonaws.com         |
|      191 | servicediscovery.amazonaws.com       |
|       47 | servicequotas.amazonaws.com          |
|     1397 | ses.amazonaws.com                    |
|      529 | shield.amazonaws.com                 |
|      319 | signer.amazonaws.com                 |
|      125 | signin.amazonaws.com                 |
|        1 | sms-voice.amazonaws.com              |
|      527 | sms.amazonaws.com                    |
|      408 | snowball.amazonaws.com               |
|     5728 | sns.amazonaws.com                    |
|        4 | sqs.amazonaws.com                    |
|     2160 | ssm.amazonaws.com                    |
|       91 | states.amazonaws.com                 |
|      493 | storagegateway.amazonaws.com         |
|   134591 | sts.amazonaws.com                    |
|      373 | support.amazonaws.com                |
|        3 | swf.amazonaws.com                    |
|        3 | synthetics.amazonaws.com             |
|        8 | tagging.amazonaws.com                |
|      260 | transcribe.amazonaws.com             |
|      154 | transfer.amazonaws.com               |
|      109 | translate.amazonaws.com              |
|      995 | waf-regional.amazonaws.com           |
|     1377 | waf.amazonaws.com                    |
|        1 | wafv2.amazonaws.com                  |
|       52 | worklink.amazonaws.com               |
|      110 | workmail.amazonaws.com               |
|      640 | workspaces.amazonaws.com             |
|      215 | xray.amazonaws.com                   |
+----------+--------------------------------------+
164 rows in set (0.85 sec)


mysql> SELECT count(*), eventName FROM logs WHERE eventSource='elasticmapreduce.amazonaws.com' GROUP BY eventName;
+----------+----------------------------+
| count(*) | eventName                  |
+----------+----------------------------+
|     2482 | ListClusters               |
|        3 | DescribeJobFlows           |
|       89 | ListSecurityConfigurations |
|        8 | ListInstances              |
+----------+----------------------------+
4 rows in set (0.04 sec)
mysql> SELECT count(*), substring(eventTime, 1, 13) as time FROM logs WHERE eventSource='elasticmapreduce.amazonaws.com' GROUP BY time;
+----------+---------------+
| count(*) | time          |
+----------+---------------+
|        1 | 2017-03-16T18 |
|       14 | 2017-05-26T02 |
|       14 | 2017-05-26T15 |
|       27 | 2017-06-10T01 |
|       14 | 2017-07-08T22 |
|       14 | 2017-08-18T15 |
|       16 | 2018-01-18T20 |
|       15 | 2018-02-27T00 |
|       30 | 2018-06-21T21 |
|       30 | 2018-06-21T22 |
|       30 | 2018-07-29T15 |
|        2 | 2018-08-08T02 |
|        2 | 2018-08-09T02 |
|        2 | 2018-08-09T18 |
|        2 | 2018-08-09T19 |
|        2 | 2018-08-10T23 |
|        2 | 2018-08-11T00 |
|        2 | 2018-08-11T21 |
|        2 | 2018-08-15T23 |
|        2 | 2018-08-16T05 |
|        4 | 2018-08-18T01 |
|        2 | 2018-08-18T21 |
|       30 | 2018-08-28T07 |
|       30 | 2018-08-30T07 |
|       30 | 2018-09-23T19 |
|       30 | 2018-10-10T20 |
|       30 | 2018-10-12T15 |
|       30 | 2018-10-17T19 |
|       34 | 2018-10-17T20 |
|       30 | 2018-10-19T00 |
|        4 | 2018-10-21T16 |
|       30 | 2018-11-23T12 |
|        4 | 2018-11-24T19 |
|        4 | 2018-11-24T21 |
|       30 | 2018-12-08T14 |
|       90 | 2018-12-11T08 |
|        4 | 2018-12-19T22 |
|       64 | 2018-12-19T23 |
|        4 | 2019-01-06T07 |
|       15 | 2019-01-16T14 |
|       30 | 2019-01-16T15 |
|       32 | 2019-03-01T00 |
|        4 | 2019-03-07T21 |
|        4 | 2019-03-07T23 |
|       32 | 2019-03-09T06 |
|        4 | 2019-04-05T09 |
|       32 | 2019-04-12T03 |
|       30 | 2019-04-25T11 |
|       32 | 2019-05-01T02 |
|       32 | 2019-05-02T12 |
|       64 | 2019-05-04T23 |
|       32 | 2019-06-06T05 |
|       32 | 2019-06-06T11 |
|        2 | 2019-06-19T02 |
|       16 | 2019-06-27T17 |
|      256 | 2019-07-08T15 |
|      256 | 2019-07-22T17 |
|        8 | 2019-07-25T22 |
|       96 | 2019-08-11T19 |
|       96 | 2019-08-16T08 |
|       32 | 2019-10-01T19 |
|       12 | 2019-11-04T00 |
|        6 | 2019-11-04T01 |
|       16 | 2019-12-16T10 |
|       14 | 2020-01-03T12 |
|       16 | 2020-01-13T08 |
|       16 | 2020-01-14T13 |
|       16 | 2020-01-14T17 |
|       16 | 2020-01-21T15 |
|       16 | 2020-02-07T07 |
|       16 | 2020-02-09T21 |
|       13 | 2020-03-10T04 |
|       16 | 2020-03-17T06 |
|        2 | 2020-03-19T04 |
|       16 | 2020-03-21T03 |
|        2 | 2020-03-29T16 |
|       16 | 2020-03-30T14 |
|       16 | 2020-04-09T13 |
|        2 | 2020-04-10T15 |
|        2 | 2020-04-11T02 |
|        2 | 2020-04-19T13 |
|       16 | 2020-04-27T21 |
|        2 | 2020-04-28T08 |
|       16 | 2020-05-12T09 |
|       16 | 2020-05-12T17 |
|        2 | 2020-05-25T14 |
|       16 | 2020-05-26T05 |
|       16 | 2020-06-01T09 |
|       16 | 2020-06-01T19 |
|       16 | 2020-06-02T17 |
|       64 | 2020-06-09T22 |
|        3 | 2020-06-10T05 |
|       16 | 2020-06-10T23 |
|       16 | 2020-07-04T05 |
|       16 | 2020-07-06T07 |
|       16 | 2020-07-06T09 |
|       16 | 2020-07-21T09 |
|       16 | 2020-07-23T15 |
|       16 | 2020-07-27T11 |
|       16 | 2020-08-03T02 |
|       16 | 2020-08-13T14 |
|       16 | 2020-08-13T16 |
|        2 | 2020-08-29T15 |
|       20 | 2020-09-11T17 |
|       14 | 2020-09-11T18 |
|       16 | 2020-09-13T10 |
|        6 | 2020-09-13T11 |
|       16 | 2020-09-17T15 |
|        1 | 2020-09-21T00 |
|        3 | 2020-09-21T04 |
|        4 | 2020-09-21T21 |
|       20 | 2020-09-24T17 |
|       14 | 2020-09-24T18 |
|       12 | 2020-09-25T22 |
|       16 | 2020-09-28T02 |
|        4 | 2020-10-06T16 |
|       16 | 2020-10-07T08 |
+----------+---------------+
117 rows in set (0.02 sec)

mysql> +----------+---------------+
    -> | count(*) | time          |
    -> ;
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '+----------+---------------+
| count(*) | time          |' at line 1
mysql> SELECT count(*), substring(eventTime, 1, 13) as time FROM logs WHERE eventSource='elasticmapreduce.amazonaws.com' GROUP BY time;
+----------+---------------+
| count(*) | time          |
+----------+---------------+
|        1 | 2017-03-16T18 |
|       14 | 2017-05-26T02 |
|       14 | 2017-05-26T15 |
|       27 | 2017-06-10T01 |
|       14 | 2017-07-08T22 |
|       14 | 2017-08-18T15 |
|       16 | 2018-01-18T20 |
|       15 | 2018-02-27T00 |
|       30 | 2018-06-21T21 |
|       30 | 2018-06-21T22 |
|       30 | 2018-07-29T15 |
|        2 | 2018-08-08T02 |
|        2 | 2018-08-09T02 |
|        2 | 2018-08-09T18 |
|        2 | 2018-08-09T19 |
|        2 | 2018-08-10T23 |
|        2 | 2018-08-11T00 |
|        2 | 2018-08-11T21 |
|        2 | 2018-08-15T23 |
|        2 | 2018-08-16T05 |
|        4 | 2018-08-18T01 |
|        2 | 2018-08-18T21 |
|       30 | 2018-08-28T07 |
|       30 | 2018-08-30T07 |
|       30 | 2018-09-23T19 |
|       30 | 2018-10-10T20 |
|       30 | 2018-10-12T15 |
|       30 | 2018-10-17T19 |
|       34 | 2018-10-17T20 |
|       30 | 2018-10-19T00 |
|        4 | 2018-10-21T16 |
|       30 | 2018-11-23T12 |
|        4 | 2018-11-24T19 |
|        4 | 2018-11-24T21 |
|       30 | 2018-12-08T14 |
|       90 | 2018-12-11T08 |
|        4 | 2018-12-19T22 |
|       64 | 2018-12-19T23 |
|        4 | 2019-01-06T07 |
|       15 | 2019-01-16T14 |
|       30 | 2019-01-16T15 |
|       32 | 2019-03-01T00 |
|        4 | 2019-03-07T21 |
|        4 | 2019-03-07T23 |
|       32 | 2019-03-09T06 |
|        4 | 2019-04-05T09 |
|       32 | 2019-04-12T03 |
|       30 | 2019-04-25T11 |
|       32 | 2019-05-01T02 |
|       32 | 2019-05-02T12 |
|       64 | 2019-05-04T23 |
|       32 | 2019-06-06T05 |
|       32 | 2019-06-06T11 |
|        2 | 2019-06-19T02 |
|       16 | 2019-06-27T17 |
|      256 | 2019-07-08T15 |
|      256 | 2019-07-22T17 |
|        8 | 2019-07-25T22 |
|       96 | 2019-08-11T19 |
|       96 | 2019-08-16T08 |
|       32 | 2019-10-01T19 |
|       12 | 2019-11-04T00 |
|        6 | 2019-11-04T01 |
|       16 | 2019-12-16T10 |
|       14 | 2020-01-03T12 |
|       16 | 2020-01-13T08 |
|       16 | 2020-01-14T13 |
|       16 | 2020-01-14T17 |
|       16 | 2020-01-21T15 |
|       16 | 2020-02-07T07 |
|       16 | 2020-02-09T21 |
|       13 | 2020-03-10T04 |
|       16 | 2020-03-17T06 |
|        2 | 2020-03-19T04 |
|       16 | 2020-03-21T03 |
|        2 | 2020-03-29T16 |
|       16 | 2020-03-30T14 |
|       16 | 2020-04-09T13 |
|        2 | 2020-04-10T15 |
|        2 | 2020-04-11T02 |
|        2 | 2020-04-19T13 |
|       16 | 2020-04-27T21 |
|        2 | 2020-04-28T08 |
|       16 | 2020-05-12T09 |
|       16 | 2020-05-12T17 |
|        2 | 2020-05-25T14 |
|       16 | 2020-05-26T05 |
|       16 | 2020-06-01T09 |
|       16 | 2020-06-01T19 |
|       16 | 2020-06-02T17 |
|       64 | 2020-06-09T22 |
|        3 | 2020-06-10T05 |
|       16 | 2020-06-10T23 |
|       16 | 2020-07-04T05 |
|       16 | 2020-07-06T07 |
|       16 | 2020-07-06T09 |
|       16 | 2020-07-21T09 |
|       16 | 2020-07-23T15 |
|       16 | 2020-07-27T11 |
|       16 | 2020-08-03T02 |
|       16 | 2020-08-13T14 |
|       16 | 2020-08-13T16 |
|        2 | 2020-08-29T15 |
|       20 | 2020-09-11T17 |
|       14 | 2020-09-11T18 |
|       16 | 2020-09-13T10 |
|        6 | 2020-09-13T11 |
|       16 | 2020-09-17T15 |
|        1 | 2020-09-21T00 |
|        3 | 2020-09-21T04 |
|        4 | 2020-09-21T21 |
|       20 | 2020-09-24T17 |
|       14 | 2020-09-24T18 |
|       12 | 2020-09-25T22 |
|       16 | 2020-09-28T02 |
|        4 | 2020-10-06T16 |
|       16 | 2020-10-07T08 |
+----------+---------------+
117 rows in set (0.02 sec)
