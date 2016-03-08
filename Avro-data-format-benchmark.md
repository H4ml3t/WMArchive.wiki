## Avro data-format benchmark

Within WMArchive project we performed benchmark of [Avro](https://avro.apache.org/) data-format. The WMArchive code contains an [Avro storage layer](https://github.com/dmwm/WMArchive/blob/master/src/python/WMArchive/Storage/AvroIO.py) and here we present various benchmarks.

### Data access on a single node

We used [json2avsc](https://github.com/dmwm/WMArchive/blob/master/src/python/WMArchive/Tools/json2avsc.py) and [json2avro](https://github.com/dmwm/WMArchive/blob/master/src/python/WMArchive/Tools/json2avro.py) tools to translate CMS FWJR JSON documents into Avro format. We generated avro file with 50k records in it. The total file size in Avro format was about 190MB. The bzip'ed Avro file shrink up-to 