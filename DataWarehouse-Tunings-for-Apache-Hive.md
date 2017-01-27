##  Aspects of tuning
 There are multiple aspects of the distributed systems (for storage and processing) which could be optimized or tuned individually or as a series of configuration changes which will help gain the desired performance and stability for datasets.
Here are the major aspects to be looked upon while working with distributed systems.
### Storage 
Storage optimization includes   
a)	Utilization of disk space while data at rest  
b)	Utilization of temp space while data is stored for intermediate processing stages  
c)	Large number of small size files vs Large files with random access  
d)	Compression of data   
e)	Skewed data storage. This means individual node(s) on the cluster has more data than the other at all the time.  

### Processing
Process optimization or processing load includes  
a)	Utilization of memory   
b)	Utilization of CPU cores  
c)	Skewed processes. This means individual worker (processing) node receives more query load.  
d)	Parallelization    

### Network usage
Network utilization optimization for a distributed processing includes  
a)	Co-locating data by storage  
b)	Co-locating process by data  
c)	Reducing number of network I/O  
d)	Compression during network transfer    

## Tuning Techniques
In general, we should try to reduce number of stages, utilize more of the memory and reduce the size of the data at processing to retrieve the required result. 
Followings are some of the techniques described in context of Hive.  
#### 1) Query re-write  
##### a.	Using windowing functions over JOIN  
Eg. 
Table DDL –  
`CREATE TABLE clicks (timestamp date, sessionID string, url string, source_ip string)   `

Query to find latest url for each sessionID –  
`SELECT clicks.* FROM  clicks  `
`inner join  `
 `(select sessionID, max(timestamp) as max_ts from clicks group by sessionID) latest   `
`on  clicks.sessionID = latest.sessionID and clicks.timestamp = latest.max_ts;  `
  
Optimized query to find latest url for each sessionID –  
`SELECT * FROM (SELECT *, RANK() over (partition by sessionID, order by timestamp desc) as rank FROM clicks) ranked_clicks WHERE ranked_clicks.rank=1;  `

##### b.	Getting distinct count   
Eg.  
Query to select count of distinct fields -  
`SELECT count(DISTINCT field) FROM tbl  `
Optimized query to leverage multiple reducers.  
`SELECT  count(1) FROM (SELECT DISTINCT field FROM tbl) t  `

##### c.	Put your predicate on JOIN instead of WHERE clause  
This is to utilize predicate push down.  
Eg.  
Normal query –  
select emp.id, sales.b from emp left join sales on (emp.id = sales.emp_id) where day_id between '2014-03-01' and '2014-05-31';  
Optimized query –  
select emp.id, sales.b from emp left join sales on (emp.id = salse.emp_id and salse.day_id between '2014-03-01' and '2014-05-31');  

##### d.	Explicitly mention map side join   
This is done automatically for the latest versions of hive. However, we can do this by mentioning all the small tables which need to be present in memory and used for map side join by using /*+MAPJOIN(table1), MAPJOIN(table2)…*/ syntax.   

#### 2) Reduce the size of the data to be processed  
##### a.	Reduce the size of the data by selecting specific columns  
Eg.   
Normal query –  
Select * from table1 ~yields 10 MB  
Optimized query –  
Select col1 from table1 ~yields 1 MB  

##### b.	Make use of subset of the table as in point a) while using them for combined selection  
Eg.  
Normal query –  
Select t1.c1, t2.c2 from t1, t2  
Optimized query –  
Select t1.c1, t2.c2 from (select c1 from t1) t1, (select c2 from t2) t2  

##### c.	Use explicit JOIN syntax along with point b)   
Eg.  
Normal query –  
Select t1.c1, t2.c2 from (select c1, c3 from t1) t1, (select c2, c3 from t2) t2 where t1.c3 = t2.c3  
Optimized query –  
Select t1.c1, t2.c2 from (select c1, c3 from t1) t1 inner join (select c2, c3 from t2) t2 on t1.c3 = t2.c3  

#### 3) Efficient execution engine  
Hive has support for performing query execution on several different engines.   
The selection of choice in order of preference should be –  
a)	Spark 	b)  Tez 		c)  Mapreduce  
This can be configured per session by setting ‘hive.execution.engine’ property into hive session.  
This can be configured for all the sessions by setting ‘hive.execution.engine’ property into hive-site.xml.  

Ref: - https://cwiki.apache.org/confluence/display/Hive/Hive+on+Tez   

#### 4) Vectorized execution  
A standard query execution system processes one row at a time. While vectorized query execution streamlines operations by processing a block of 1024 rows at a time. Within the block, each column is stored as a vector (an array of a primitive data type).  
Hive configuration parameter to enable vectorized exection is ‘hive.vectorized.execution.enabled’.  

Go through the link in reference for in-depth usage.  
Ref: - https://cwiki.apache.org/confluence/display/Hive/Vectorized+Query+Execution   

#### 5) Cost based optimization  
CBO in latest hive versions performs optimization based on query cost.   
This includes following major optimizations  
a.	Ordering of the joins ie. keep larger tables at the right side of the joins  
b.	Type of join to perform ie. Common join, multiway join, map-side join, bucket map join, skew join  
c.	Degree of parallelism ie. Number of reducers to be used  
d.	Map side join  
Hive configuration parameters –  
 hive.cbo.enable=true;  
 hive.compute.query.using.stats=true;  
 hive.stats.fetch.column.stats=true;  
 hive.stats.fetch.partition.stats=true;  

Pre-compute the statistics for execution with following sqls(this is time consuming) –   
	analyze table tweets compute statistics;  
	analyze table tweets compute statistics for columns sender, topic;  
	analyze table tweets compute statistics for columns;  
  
Ref: - https://cwiki.apache.org/confluence/display/Hive/Cost-based+optimization+in+Hive  
http://hortonworks.com/blog/hive-0-14-cost-based-optimizer-cbo-technical-overview/  
https://cwiki.apache.org/confluence/display/Hive/MapJoinOptimization  

#### 6) Table storage format  
Hive can store its tables into several different file formats. Followings are the formats to be used in order of preference.   
a)	ORC b) RC c) sequence d) Text  
Hive configuration property –  
  hive.default.fileformat  
Use create table ddl syntax for specifying table specific storage format.  
Ref: - https://cwiki.apache.org/confluence/display/Hive/LanguageManual+ORC  
http://hortonworks.com/blog/orcfile-in-hdp-2-better-compression-better-performance/  

Also, there is a scope of improvement when the data is stored for intermediate processing. It would be better to use efficient serialization mechanism (eg. Avro) for such temporary storage.  

#### 7) Table partitioning  
Table partitioning is very helpful for query performance as well as any load operations.  Partitioning will split the table horizontally based on the values inside partitioned columns. Whenever a table is increasing in size consider partitioning it. Also, make use of partitioned columns for where conditions and sampling of specific valued data on partitioned column.  
Use create table, alter table ddl syntax for specifying table specific partitions.  
Consider Dynamic Vs Static Partitions  

Ref: - http://blog.cloudera.com/blog/2014/08/improving-query-performance-using-partitioning-in-apache-hive/  

#### 8) Table bucketing  
Table bucketing will apply the data distribution logic based on the given distribution column values into given number of buckets. This will ensure that the data is distributed evenly across the nodes in cluster. This will help in resolving the skewed storage. This improves the join performance while joining on bucketed columns by co-locating the file storage on similar buckets.  
Hive configuration of using bucket joins –  
hive.optimize.bucketmapjoin  
Ref: - https://cwiki.apache.org/confluence/display/Hive/LanguageManual+DDL+BucketedTables  
http://hadooptutorial.info/bucketing-in-hive/   

#### 9) De-normalization  
As per the standard data warehouse practice, we need to merge the smaller tables into larger ones when they land on to the Hadoop file system. This could be done by analyzing if the tables are mostly joined together and used in conjunction with each other. This is purely applied to the business requirement identification.  
Ref: - http://www.ibm.com/developerworks/library/bd-hivewarehouse/  
http://searchdatamanagement.techtarget.com/definition/denormalization  
http://www.jamesserra.com/archive/2011/10/denormalizing-dimension-tables/  

#### 10) Use of data compression  
Map/reduce output data can be compressed and used for shuffling to reduce the data load over network. However, this approach increases cpu core consumption.  
Hive configuration for using compression –  
hive.exec.compress.intermediate  
hive.intermediate.compression.codec  
hive.intermediate.compression.type  

Ref: - http://hadooptutorial.info/enable-compression-in-hive/  
http://spryinc.com/blog/compression-hive  

#### 11) Parallel execution  
This is turned on by default. Increasing the number of mappers with the available memory to each mapper helps parallelizing the execution. However, this will split the files into very small parts and final result consolidation will get affected.   

Hive + Yarn configuration parameter for using parallelism –  
hive.exec.parallel  
mapreduce.job.maps  
mapreduce.map.memory.mb  
mapreduce.map.cpu.vcores  
mapreduce.job.reduces  
mapreduce.reduce.memory.mb  
mapreduce.reduce.cpu.vcores  
mapreduce.input.fileinputformat.split.maxsize  
hive.merge.mapfiles  
tez.grouping.min-size  
tez.grouping.max-size  

JVM related optimization parameters  
mapred.child.java.opts  

Ref: - https://cwiki.apache.org/confluence/display/TEZ/How+initial+task+parallelism+works  
https://www.mapr.com/blog/best-practices-yarn-resource-management  
http://ppanyukov.github.io/2015/07/13/hadoop-configure-memory-and-cpu-for-hive.html  

#### 12) Using ordered data  
Ordering the data is one of the important task of data processing to achieve correct results. However, it is a costly operation because there is a less opportunity to make it run in parallel. Take a look at the reference link to understand details of processing order by clause in hive.  

While data is being transformed and migrated over the warehouse there is an opportunity for sorting them based on the most commonly used sorted columns. If this is done at the time of migration then based on this knowledge we can remove the ordering from the sub sequent processing.   
If the data does not require total ordering then avoid doing it. Local data set ordering can be done using distribute by and sort by.  

Ref: - https://cwiki.apache.org/confluence/display/Hive/LanguageManual+SortBy  
http://www.tutorialspoint.com/map_reduce/map_reduce_algorithm.htm  
https://cwiki.apache.org/confluence/display/Hive/LanguageManual+SortBy  

#### 13) Authorization and privileges  
The execution engine needs to have access to all the required resources at all the time of execution. Followings are some of the points needs to be reviewed for identification of resources provided for processing –  
a.	Job execution queue  
b.	Access to job logs  
c.	Table / File level privileges   
d.	Temporary storage limit  

#### 14) Input data format selection  
Hive uses CombinedHiveInputFormat as default input format for the job data. This helps in optimizing the number of small splits and improving the input data chunk to the map tasks. This might affect the number of mappers spawned for the job. In Tez, default input format is InputFormat so that it can get as many mappers as input splits.   

Hive configuration parameters for input data format –  
mapred.max.split.size  
mapred.min.split.size  
mapreduce.input.fileinputformat.split.maxsize  
mapreduce.input.fileinputformat.split.minsize  
hive.input.format  

Ref: - http://www.hadooptpoint.com/hadoop-hive-input-format-selection/  
https://cwiki.apache.org/confluence/display/Hive/Hadoop-compatible+Input-Output+Format+for+Hive  
https://cwiki.apache.org/confluence/display/Hive/SerDe  


#### 15) UDF usage  
Hive UDFs, UDAFs and UDTFs are mostly used in the processing of the data as they are very powerful constructs. Also, there are number of custom UDFs used to achieve desired result. While using any of these UDFs, make sure to debug them for all the types on input it takes. Validate individual UDFs for its performance.   
Verify the usage of the too many UDFs. Verify usage of unnecessary UDFs.   
For example,   
-	Unnecessary use of explode functionality  
-	UDFs nesting  
-	Multiple UDFS vs conjugated UDF  

##  References  

Details on Jobs & Stages - https://github.com/GoogleCloudPlatform/appengine-mapreduce/wiki/1.2-Jobs-and-Stages  
Data Algorithm Book - https://www.safaribooksonline.com/library/view/data-algorithms/9781491906170/ch01.html  
Map Join Optimizations - https://cwiki.apache.org/confluence/display/Hive/LanguageManual+JoinOptimization  
https://cwiki.apache.org/confluence/display/Hive/MapJoinOptimization  
Tips by David Streever –
https://streever.atlassian.net/wiki/display/HADOOP/Hive+Performance+Tips  
Hive windowing / analytics functions –  
https://cwiki.apache.org/confluence/display/Hive/LanguageManual+WindowingAndAnalytics  
https://thinkbiganalytics.com/sql-window-functions-in-hive/  
 






