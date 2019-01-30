This command generates a Population Reference Graph (PRG) and other supporting data structures.

# Usage

```
gramtools build --gram-directory ./gram --vcf ./vcf --reference ./reference --max-read-length 150
```
**Note**: if the vcf contains overlapping records, the later overlapping portions are ignored.

| parameter           | description                                                                            |
|---------------------|----------------------------------------------------------------------------------------|
| `--gram-directory`  | output directory for gramtools build files (created if missing)                        |
| `--vcf`             | input variant call file detailing genetic variants                                     |
| `--reference`       | generic reference genome which compliments the VCF                                     |
| `--prg`             | a Population Reference Graph file (avoids the need for `--vcf` and `--reference`)      |
| `--max-read-length` | maximum read length used during the `quasimap` command                                 |