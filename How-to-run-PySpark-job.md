## How to run PySpark job

WMArchive provides ability to run used-based code via PySpark APIs on HDFS. User should define his/her own extract function, see example [here](https://github.com/dmwm/WMArchive/blob/master/src/python/WMArchive/PySpark/RecordReader.py) and then invoke [myspark](https://github.com/dmwm/WMArchive/blob/master/bin/myspark) script

```
myspark --hdir=hdfs:///user/valya/test/hive/data
        --schema=hdfs:///user/valya/test/hive/fwjr.avsc
        --verbose
```

The code will access provided data area on HDFS (hdir parameter), read records using provided schema and collect results via user-based (or default) [extract](https://github.com/dmwm/WMArchive/blob/master/src/python/WMArchive/Tools/myspark.py#L34) function.