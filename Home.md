# Welcome to the psb wiki!

## Draft design
`psb` can be used to benchmark PromQL query performance across multiple workers/clients against a Promscale instance.

### CLI
* `psb` will take following input
  - Query file path
  - Number of workers to spawn
  - Number of iterations to do over given set of queries OR duration for which tool should keep running those set of queries
  - Max query execution time to wait for. It will be used as http client timeout.

* Actual CLI will look like this
```
psb
  -f <query-file-path>
  -n <number-of-workers>
  [-i <iterations> -d <duration>]
  -timeout <duration>
  -show-details to indicate if we want detailed query level report
```

### Design details
If we are going to benchmark anything like HTTP server, biggest bottleneck could be network bandwidth available at client end as well as server end. If server has bigger capacity, care needs to be taken to make sure that we are not bottlenecked at client end. If we are we might need to spread the traffic over multiple client machines.

For benchmarking Promscale, unless queries are pulling lots and lots of data, network io is not going to be a bottleneck. Considering this case and to keep scope limited for 1st version, I am not thinking of doing anything to spread clients across multiple machines.

This is how `psb` will work overall
* Parse input flags
* Read queries from input and keep them ready for distribution to workers
* Based on input start workers. Each worker is 1 go-routine.
* Based on user input, each worker will run for N iterations or D duration. Main goroutine will wait for all workers to finish their job.
* Its responsibility of worker to keep track of query performance numbers and record those details.
* When workers are done (OR optional Ctrl-C handler is executed) main goroutine grabs performance numbers from all workers. It then merges them to prepare summary and detailed report.
* Prints detailed report and exits.

#### Handling timestamps and support of query types
* Input `obs-queries.csv` uses 13digit timestamp. i.e. its providing it in milliseconds. I am thinking of assuming that input timestamps will always be in milliseconds and fixing my parsing to that.
* All the queries in this file are range queries. Changing from range queries to instant queries is not big thing to do, but again, for 1st iteration, I am thinking of fixing the query type to range-query.
