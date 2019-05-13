# Performance

## Multi-threading

* Scheduling
* Mutex/locks per site in grouped_allele_counts; or map-reduce (each thread gets its own coverage structure, and reduce later)

## Read filtering

* Bloom filter on kmers in (variant sites of) prg; then reads must have all constituent kmers in filter, to get mapped

## Grouped alleles representation
	1. Represent as a set-trie (see https://hal.inria.fr/hal-01506780/document)
		Implementations are already available, but not in C++:
			Java: https://github.com/SmartDataAnalytics/TagMap
			Rust: https://github.com/makoConstruct/set_trie
			C++: us?
