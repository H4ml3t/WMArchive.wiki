## Tools
Here we outline useful tools used by WMArchive. All tools are written in python and associative bash wrapper script is provided for each of them (this is mostly for convenience, e.g. setup proper PYTHONPATH):
 
**dump2hdfs** tool dumps file into HDFS as is, i.e. it will neither modify file content or convert it into Avro format. This is useful to store some files into HDFS, e.g. avro schema files.
```
dump2hdfs --help
usage: PROG [-h] [--fin FIN]

optional arguments:
  -h, --help  show this help message and exit
  --fin FIN   Input avro schema file
```

**json2avsc** tool is designed to convert given JSON data file into Avro schema file.
```
json2avsc --help
usage: PROG [-h] [--fin FIN] [--fout FOUT]

optional arguments:
  -h, --help   show this help message and exit
  --fin FIN    Input JSON file
  --fout FOUT  Output Avro schema file
```

**mongo2hdfs** tool migrate data from MongoDB into HDFS based on ```mongodb``` storage record type, i.e. it reads records with ```mongodb``` storage type from MongoDB and dumps them into HDFS. After successful dump it updates MongoDB storage types to ```hdfsio```.
```
mongo2hdfs --help
usage: PROG [-h] [--mongo MURI] [--hdfs HURI]

optional arguments:
  -h, --help    show this help message and exit
  --mongo MURI  MongoDB URI
  --hdfs HURI   HDFS URI
```

**mongocleanup** performs clean-up of data records in MongoDB. It is based on two factors, first, only records with ```hdfsio``` storage type are read and, second, only those which exceeds their lifetime are wiped out from MongoDB.
```
mongocleanup --help
usage: PROG [-h] [--mongo MURI] [--tstamp TSTAMP]

optional arguments:
  -h, --help       show this help message and exit
  --mongo MURI     MongoDB URI
  --tstamp TSTAMP  Lifetime timestamp
```