# Hadoop commands
* http://hortonworks.com/hadoop-tutorial/using-commandline-manage-files-hdfs/

# Spark Java API
* http://spark.apache.org/examples.html

# Hadoop/Spark setup tutorials followed
* http://tecadmin.net/setup-hadoop-2-4-single-node-cluster-on-linux/
* https://blog.insightdatascience.com/spinning-up-a-free-hadoop-cluster-step-by-step-c406d56bae42#.lwlo8jpd3
    * Web archive: http://web.archive.org/web/20161213175716/https://blog.insightdatascience.com/spinning-up-a-free-hadoop-cluster-step-by-step-c406d56bae42?gi=71fc0bb66e4f
* http://blog.insightdatalabs.com/spark-cluster-step-by-step/
    * Web archive: http://web.archive.org/web/20161207165703/http://blog.insightdatalabs.com/spark-cluster-step-by-step/
* Better way of settingup up passwordless: https://medium.com/@luck/setup-passwordless-ssh-on-ubuntu-16-04-7ac81592fee6

# Using Spark with Java
 * Spark GIT repository for examples - http://github.com/apache/spark/tree/master/examples/src/main/java/org/apache/spark/examples
 * Uses Maven for build
 * First installation setup: 
   http://spark.apache.org/docs/latest/programming-guide.html#linking-with-spark
 * To use Spark SQL
    + Add spark-sql dependency
      > http://stackoverflow.com/questions/36302922/spark-sql-package-not-found
   
    + Follow: http://spark.apache.org/docs/latest/sql-programming-guide.html#json-datasets

# Starting Hadoop/YARN/Spark
logging in to `spark`
1. Install [PuTTY](http://www.putty.org/). 
2. Using the basic configuration, login to host `spark1`. 
3. Enter username and password.
```
su - hadoop

cd /usr/local/hadoop/sbin
./start-dfs.sh
./start-yarn.sh

cd /usr/local/spark/sbin
./start-all.sh
```
   