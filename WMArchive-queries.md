## WMArchive queries
The queries in WMArchive should be placed via GET/POST requests and we need to support flexible Query Language (QL).
Due to limitation of GET request we foresee to use POST to place the queries into WMArchive data-service. Due to flexibility and exchange in underlying storage technology we probably should use JSON format for user queries, e.g.

```
{"lfn":"bla*123.root", "task": "bla", "run":[1,2,3]}
```

### Query Language
The QL should be flexible enough to accommodate user queries, see next section. For that we can use JSON document to define our queries, see example in previous section. Since we're going to use nested structure in our FWJR documents we need to refer them via dot notations, e.g. ```output.inputDataset```, ```meta_data.agent_ver```, etc. Usage of JSON for queries can be easily translated into [MongoDB QL](https://docs.mongodb.org/manual/tutorial/query-documents/). Here is simplest QL rule definitions (mostly aligned with MongoDB QL):

* input query should be in form of JSON
* the query JSON should contain only key-value pairs, no nested structures
* the supported data types for values would be int, float, string and list of those
* user can send multiple set of conditions which translates into AND set
* user can send alternative conditions via ```{"$or": [JSON1, JSON2]}``` structure.
* user can specify ```$gt, $lt``` operators for greater than, less than use cases

The WMArchive code will translate user query either into Mongo DB one or the one suitable for querying documents
on HDFS. Here are few examples of QL syntax

```
# use multiple keys
{"task":"abc", "run":1}

# use patterns
{"lfn":"/a/v/b*/123.root"}

# use or conditions
{"$or": [{"task":"abc", "lfn":"/a/v/b*/123.root"}, {"run":[1,2,3]}]}

# use array values, i.e. find docs with all given run numbers
{"run":[1,2,3]}

# usage of $gt, $lt operators
{"run":{"$gt":1})
```

### Example of user queries
Based on current [document structure](https://raw.githubusercontent.com/vkuznet/WMArchive/master/test/data/samples/fwjr_prod.json) we can foresee the following queries:

* Find documents based on provided LFN or its pattern, see [here](https://github.com/vkuznet/WMArchive/blob/master/test/data/samples/fwjr_production.py#L8)
* Find documents for given [agent meta-data](https://github.com/vkuznet/WMArchive/blob/master/test/data/samples/fwjr_production.py#L4)
* Find documents for [chain attributes](https://github.com/vkuznet/WMArchive/blob/master/test/data/samples/fwjr_production.py#L21) such as ```input.runs```, ```output. acquisitionEra``` or ```output.applicationVersion```, ```output.inputDataset``` or ```output.outputDataset```
* Find documents for given [task name](https://github.com/vkuznet/WMArchive/blob/master/test/data/samples/fwjr_production.py#L114)

Any combination of aforementioned conditions is also possible

### QL keys
We may need to simplify user life and give them restricted set of keys which will be used by QL. For example
```lfn``` will refer to ```LFNArray```, ```agent.version``` can be translated into ```meta_data.agent_ver```, etc. I think the translation layer will come later when we'll settle down on schema and QL implementation.