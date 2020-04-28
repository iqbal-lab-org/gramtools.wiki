This command generates a Population Reference Graph (PRG) and other supporting data structures.

# Usage

## vcf and ref
```
gramtools build --gram_dir ./gram --vcf ./vcf --reference ./ref 
```

## prg and ref
```
gramtools build --gram_dir ./gram --prg ./prg --reference ./ref 
```

The prg can have been made using gramtools on a vcf and ref, or using [make_prg][make_prg] on a multiple sequence alignment.
The latter allows for nested variation.


# Params

| parameter           | description                                                                            |
|---------------------|----------------------------------------------------------------------------------------|
| `--gram_dir`        | output directory for gramtools build files (created if missing)                        |
| `--vcf`             | input variant call file detailing genetic variants                                     |
| `--prg`             | a Population Reference Graph file (avoids the need for `--vcf` and `--reference`)      |
| `--ref`             | reference genome used for prg construction (--vcf) or validating the prg (--prg)       |
| `--kmer_size`       | size of kmer for indexing the prg                                                      |


[make_prg]: https://github.com/rmcolq/make_prg
