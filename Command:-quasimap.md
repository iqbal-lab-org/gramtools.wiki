This command generates coverage information given reads and a Population Reference Graph (PRG).

The PRG is contained with the gram directory which is generated using the gramtools `build` command. Other supporting data structures are also contained within the gram directory.

# Usage

```gramtools quasimap --gram-directory ./gram --reads ./reads```

| parameter          | description                                                                      |
|--------------------|----------------------------------------------------------------------------------|
| `--gram-directory` | `build` command output directory                                                 |
| `--reads`          | input read samples fastq file (parameter can be used multiple times)             |
| `--run-directory`  | output directory for generated coverage files; default: `./gram/quasimap_outputs`|
| `--max-threads=1`  | number of OpenMP threads to use                                                  |

# Output
The files described in this section are generated and stored within the directory specified by `--run-directory`.

#### allele_base_coverage.json
This file contains per base coverage counts for alleles.

Consider a read which maps exactly to the PRG and overlaps some number of allele bases. Allele base counts are incremented for every overlapping read. This file contains separate counts for each allele base.

##### Example
The following example consists of two sites. The first site consist of two alleles and the second site consists of three alleles.

```JSON
{
	"allele_base_counts": [
		[
			[0, 0, 0],
			[1, 1, 0]
		],
		[
			[0, 0, 1],
			[2, 2, 0],
			[2, 2, 0, 1, 3]
		]
	]
}
```
The third allele of the second site consists of five bases and therefore five counts: `[2, 2, 0, 1, 3]`.

```python
first_site = data["allele_base_counts"][0]
second_site = data["allele_base_counts"][1]

assert second_site[2] == [2, 2, 0, 1, 3]
```
