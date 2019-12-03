This command infers a single (haploid) path through the Population Reference Graph (PRG). The path is selected using coverage information generated via the `quasimap` command.

# Usage
```
gramtools infer --run-dir ./run
```

| parameter              | description                                                     |
|------------------------|-----------------------------------------------------------------|
| `--run-dir`            | directory specified in `quasimap` containing coverage files and which will contain the output vcf and fasta.             |

## Options

* `--mean-depth` : the expected depth of coverage at each variant site. By default, is the average coverage at each variant site found during `quasimap`
* `--error-rate` : the expected per base sequencing error rate. By default, is estimated from the per-base quality in the reads given to `quasimap`.