# Usage
```
gramtools discover --gram-directory ./gram --reads ./reads --inferred-vcf ./infer.vcf --output-vcf ./discover.vcf
```

| parameter              | description                                                     |
|------------------------|-----------------------------------------------------------------|
| `--gram-directory`     | output directory for gramtools build files (created if missing) |
| `--reads`              | quasimap run directory which contains coverage data             |
| `--inferred-vcf`       | output fasta file path                                          |
| `--output-vcf`         | mean coverage depth                                             |