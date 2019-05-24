CREATE TABLE student_05 (name string, gender string, age int, class int, score int) row format delimited fields terminated by ',' stored as textfile;   
LOAD DATA LOCAL PATH

list_namespace list

DML
create 'table','family1','family2'

create_namespace
drop_namespace

disable 'tabla'
drop 'tabla'

DDL
put 'table','key','family:column','value'   
get 'table','key'[,'family:column']   
scan 'table',{COLUMNS=>'family'}   
scan 'cga_ingo', {STARTROW=>'123002','LIMIT'=>2}   
delete 'table','key','family:column'   
deleteall 'table','key'   

spark-shell --master local[1]   
val path = "file:///data/wordcount.txt"   
val path = "hdfs://node-master1jpgM:9820/data/wordcount.txt"   
//HDFS/HDFS Summary/NameNode/   
val rdd = sc.textFile("/FileStore/tables/wordcount.txt")   
val wordcounter = rdd.flatMap(line => line.split(" ")).map(word => (word, 1)).reduceByKey((valueA, valueB) => valueA + valueB)   

import tensorflow as tf
sess = tf.InteractiveSession()
w1 = tf.Variable(tf.random_normal([2,3],mean=1.0,stddev=1.0))
matx_cons = tf.constant(0.7,0.9)
