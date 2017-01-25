### Problem:~
A typical bigdata processing appliction includes running Hadoop MapReduce jobs, Hive queries and hql files and Spark submit jobs. 
This is mostly accomplished by puting the hadoop job command, hive beeline command and spark submit command into a platform specific shell script or batch files.
The order of execution is defined in some platform specific way. The job/task completion status/logs are captured and rendered in some specific way.
We need a tool or framework to handle these execution flow and the execution flow in a neutral way.

### Solution:~
Use Jenkins' Pipeline plugin to define your workflows in Groovy language.
Jenkins' pipeline plugin doc - https://jenkins.io/doc/book/pipeline/