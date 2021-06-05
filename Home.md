Welcome to the psb wiki!

# Draft design
`psb` can be used to benchmark PromQL query performance across multiple workers/clients against a Promscale instance.

* `psb` will take following input
  - Query file path
  - Number of workers to spawn
  - Number of iterations to do over given set of queries OR duration for which tool should keep running those set of queries
  - Max query execution time to wait for. It will be used as http client timeout.

* This is how tool will be executed
```
psb
	-f <query-file-path>
	-n <number-of-workers>
	[-i <iterations> -d <duration>]
	-timeout <duration>
	-show-details to indicate if we want detailed query level report
```


