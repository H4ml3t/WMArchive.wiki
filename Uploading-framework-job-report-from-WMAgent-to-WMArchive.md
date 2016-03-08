### Steps uploading Framework Job report

1. When FWJR came back from worker node, JobAccountant puts the data in agent couchdb with **ready** state

```
# complete fwjr document
fwjrDocument = {"_id": "%s-%s" % (job["id"], job["retry_count"]),
                "jobid": job["id"],
                "retrycount": job["retry_count"],
                "archivestatus": **"ready"**,
                "fwjr": jsonFWJR,
                "type": "fwjr"}
``` 

2. ArchiveDataReporter component polls the the data, convert the format for WMArchive then upload bulk data.

### Related code link

