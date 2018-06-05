Welcome to the **gramtools** wiki!

# Overview
Gramtools builds a directed acyclical graph (DAG) of genetic variation from a population of genomes. Given sequence data from a haploid individual, alleles on the graph are annotated with coverage information. A personalised reference genome (PRG) for the sample being studied can then be inferred from the annotated graph. The infered PRG is the closest recombinant of genomes in the graph.

# Future Enhancements
Future work will extend functionality to support the following:
* diploid inference
* mixed ploidy inference
* novel variant discovery.

# Toy Dataset Example
#### 1. Get data
- Download data: [gramtools_toy_dataset.zip](https://github.com/iqbal-lab-org/gramtools/wiki/gramtools_toy_dataset.zip)
- Extract
- `$ cd gramtools_toy_dataset`

#### 2. Build
```
$ gramtools build --gram-directory ./gram --vcf ./sites_vcf.sorted --reference ./NC_000962.2_modified.fasta
```

#### 3. Quasimap
```
$ gramtools quasimap --gram-directory ./gram --reads ./random_simulated_reads --output-directory ./quasimap_output
```

#### 4. Infer personal reference
```
$ gramtools infer --gram-directory ./gram --mean-depth 20 --error-rate 0.01 --quasimap-directory ./quasimap_output --output-fasta ./personal_reference.fasta
```