Welcome to the **gramtools** wiki!

# Overview
Gramtools builds a directed acyclical graph (DAG) of genetic variation from a population of genomes. Given sequence data from a haploid or diploid individual, alleles on the graph are annotated with coverage information. A personalized reference for the sample being studied can then be inferred from the annotated graph. The infered reference is the closest recombinant of genomes in the graph.

# Future Enhancements
Future work will extend functionality to support the following:
* mixed ploidy inference
* novel variant discovery.

# Toy Dataset Example
#### 1. Get data
- Download data: [gramtools_toy_dataset.zip](https://github.com/iqbal-lab-org/gramtools/wiki/gramtools_toy_dataset.zip)
- Extract
- `$ cd gramtools_toy_dataset`

#### 2. Build
```
$ gramtools build --all-kmers --gram-dir ./gram --vcf ./vcf_file.vcf --reference ./NC_000962.2_modified.fasta
```

#### 3. Quasimap
```
$ gramtools quasimap --gram-dir ./gram --run-dir ./run --reads ./random_simulated_reads
```

#### 4. Infer personal reference
```
$ gramtools infer --run-dir ./run
```