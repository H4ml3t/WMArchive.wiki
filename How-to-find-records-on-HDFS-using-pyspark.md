## How to find records on HDFS using pyspark

We developed tools to use pyspark platform in order to run Map-Reduce job, see [myspark](https://github.com/dmwm/WMArchive/blob/master/src/python/WMArchive/Tools/myspark.py).

It based on idea of using pyspark to look-up Avro files on HDFS. Each file then can be loaded into spark context object and processed via Map-Reduce functions. We can use the same idea to find records on HDFS. For that we provide [RecordFinder](https://github.com/dmwm/WMArchive/blob/master/src/python/WMArchive/PySpark/RecordFinder.py) class. It defines MapReduce class whose purpose to select records based on provided spec. The latter is just python dictionary which can be passed to myspark. The class has basic spec parser (which so far only convert strings into regex patterns) and match function. The latter check if given record matches the given spec. If conditions are met the mapper method of MapReduce will return such record, otherwise it returns empty dict. The reducer method collect all records and filter out empty ones. At the end we'll have list of found records.

### Benchmark
I put 675K records into six different directories where each directory contains worths of 135K records. Then I run myspark job as following:

```
time ./myspark --hdir=hdfs:///user/valya/wmarchive/data/2016/*/*
--schema=hdfs:///user/valya/wmarchive/fwjr.avsc
--script=/data/wma/test/RecordFinder.py
--spec=spec.json
```

here the [myspark](https://github.com/dmwm/WMArchive/blob/master/bin/myspark) is bash wrapper around spark-submit command which calls [myspark.py](https://github.com/dmwm/WMArchive/blob/master/src/python/WMArchive/Tools/myspark.py) python script. We pass location pattern on HDFS for our data (they are located at 2016/MM/DD areas) and location of the schema file. Finally we provide our [RecordFinder](https://github.com/dmwm/WMArchive/blob/master/src/python/WMArchive/PySpark/RecordFinder.py) module which contains MapReduce class discussed above. And, we supply `spec.json` file which contains our query:

```
{"task": "/AbcCde_Task_Data_test_(7842|2526|3820|4291)/RECO"}
```

The query represents a pattern we're looking for in task field, i.e. we extract some records with specific record names.

The job run on vocms013 and yield the following results (I only modified RecordFinder to return task names).

```
('Mapper records', 675000)
{'nrecords': 20, 'result': [u'/AbcCde_Task_Data_test_7842/RECO', u'/AbcCde_Task_Data_test_2526/RECO',
 u'/AbcCde_Task_Data_test_3820/RECO', u'/AbcCde_Task_Data_test_4291/RECO', u'/AbcCde_Task_Data_test_7842/RECO',
 u'/AbcCde_Task_Data_test_2526/RECO', u'/AbcCde_Task_Data_test_3820/RECO', u'/AbcCde_Task_Data_test_4291/RECO',
 u'/AbcCde_Task_Data_test_7842/RECO', u'/AbcCde_Task_Data_test_2526/RECO', u'/AbcCde_Task_Data_test_3820/RECO',
 u'/AbcCde_Task_Data_test_4291/RECO', u'/AbcCde_Task_Data_test_7842/RECO', u'/AbcCde_Task_Data_test_2526/RECO',
 u'/AbcCde_Task_Data_test_3820/RECO', u'/AbcCde_Task_Data_test_4291/RECO', u'/AbcCde_Task_Data_test_7842/RECO',
 u'/AbcCde_Task_Data_test_2526/RECO', u'/AbcCde_Task_Data_test_3820/RECO', u'/AbcCde_Task_Data_test_4291/RECO']}

real    3m59.599s
user    14m22.915s
sys     0m13.210s
```

So, we processed 675K records in about 4 minutes. All found records matches our provided criteria.