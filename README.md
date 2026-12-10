# Reconstructing the primary quartet in Yoo et al. (2025)

This update measures how posterior decoding and the choice of alignment export affect the primary human–chimpanzee–gorilla–Sumatran orangutan quartet from Yoo et al., *Complete sequencing of ape genomes*. Each value is the mean probability of the two discordant topologies over positions with a concrete nucleotide in all four assemblies.

| Native reference | Region | Fully called bases | Linked TRAILS backward pass | Corrected backward pass | Difference |
|---|---|---:|---:|---:|---:|
| Human | Autosomes | 2,389,647,717 | 33.979% | 36.961% | +2.983 percentage points |
| Human | X | 129,370,617 | 12.198% | 21.219% | +9.021 points |
| Sumatran orangutan | Autosomes | 2,411,927,570 | 33.871% | 36.862% | +2.991 points |
| Sumatran orangutan | X | 129,213,602 | 11.934% | 20.964% | +9.030 points |

**Decoder effect.** The two columns use the same observations and parameters. Summing all eight hidden paths in a two-state example gives a middle-site probability of 0.29264560. The linked routine gives 0.54850983. Transposing the matrix in the backward update recovers the exact answer. The corrected result also agrees with exhaustive enumeration of 19,683 paths per real quartet matrix. [Pinned implementation](https://github.com/rivasiker/trails/blob/97a8fe37767e3daf4317c15f9eaff722fe9c04cb/src/trails/optimizer.py#L200-L218)

**Reference effect.** With the corrected decoder fixed, switching exports changed mean posterior discordance by −0.100 points on autosomes and −0.255 on X, using unrounded totals. The backward correction leaves the forward likelihood unchanged. In a separate one-parameter fit, changing the export lowered the interpolated autosomal estimate of human–chimpanzee ancestral effective size from approximately 172,153 to 169,866. Split times and all other parameters were held fixed.

**What the study reported.** The approximately 39.5% autosomal and 24% X estimates pool haplotypes. This reconstruction covers only the primary quartet and uses explicit assumptions about the fitted parameters and block processing. Measuring the effect on the published estimates requires the original software version, processed blocks, parameter vectors and posterior aggregation. Independent confirmation of this reconstruction is open. [Study](https://doi.org/10.1038/s41586-025-08816-3) · [Supplementary Table VI.26](https://pmc-oa-opendata.s3.amazonaws.com/PMC12058530.1/41586_2025_8816_MOESM4_ESM.xlsx)

**Reproduce the result.** Download the [evidence archive](https://raw.githubusercontent.com/r3l1c7/yoo-2025-trails-audit/v1/yoo_hcgo_evidence.zip) and its [SHA-256 checksum](./yoo_hcgo_evidence.zip.sha256). Its SHA-256 is `bf2997b4a36135a7b0e153894495dd23bb41643b4c9a2ee7947595afb4fcf6d1`. Open `AUDIT_REPORT.md` for the full analysis and `REPRODUCTION.md` for commands. The archive includes the one-line patch, real-input fixtures, per-block results and all denominators. The [replay log](./bundle_replay.txt) records verification from a clean extraction.
