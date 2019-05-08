# Performance

## Multi-threading

* Scheduling
* Mutex/locks per site in grouped_allele_counts; or map-reduce (each thread gets its own coverage structure, and reduce later)

## Read filtering

* Bloom filter on kmers in (variant sites of) prg; then reads must have all constituent kmers in filter, to get mapped