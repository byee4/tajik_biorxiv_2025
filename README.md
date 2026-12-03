# Stress Granules Underlie Acute Myeloid Leukemia Stem Cell Survival and Stress Adaptation

Code for the G3BP1 eCLIP processing in:

> Tajik A, Tsao E, Jahangiri S, Seale B, Yee BA, Naritomi JT, Balde Z, Cathelin S, Keyvani Chahi A, Li L, Chen HT,
> Wong N, Liu L, Joshi P, Moreira S, McCloskey CW, Khan S, Rothamel KL, Boutzen H, Bansal S, Zeng AGX, Aigner S,
> Lu Y, Dick JE, Kislinger T, Khokha R, Minden MD, Gingras A-C, Yeo GW, Hope KJ.
> **Stress Granules Underlie Acute Myeloid Leukemia Stem Cell Survival and Stress Adaptation.**
> *bioRxiv* (2025), posted 2025-01-17. doi:[10.1101/2025.01.14.632811](https://doi.org/10.1101/2025.01.14.632811)

An earlier abstract of the same work: *Experimental Hematology* (2024), abstract 3171,
doi:[10.1016/j.exphem.2024.104491](https://doi.org/10.1016/j.exphem.2024.104491).

This repo holds only B. Yee's code: the Skipper eCLIP runs for THP-1 and primary AML. The RNA-seq, proteomics,
BioID, GSEA, eCLIP/RNA-seq integration and ENCODE comparisons were done by co-authors and are not included
(see "Co-author analyses").

## Data

| Accession | Content |
|---|---|
| [GSE343040](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE343040) | SuperSeries (public 2026-12-01) |
| [GSE283986](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE283986) | THP-1 shG3BP1 vs shScramble RNA-seq (co-authors) |
| [GSE343039](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE343039) | THP-1 G3Ib vs DMSO RNA-seq (co-authors; not in the preprint) |
| [GSE284260](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE284260) | G3BP1 eCLIP, THP-1 and primary AML (this code). Embargoed as of 2026-12-02; not in GSE343040 |

The preprint gives no accession numbers. The eCLIP data (20 libraries, 4 processed files; submission sheet
`permanent_data/GEO/eclip_info_amanda_AT_BY.xlsx`) were submitted as GSE284260 (submitted 2024-12-13, private until 2028-12-13). Its reviewer record lists the 20
libraries of the submission sheet (GSM8681128-GSM8681147, THP-1 `G3BP1_{UT,HS}` and primary AML `AML_{CTRL,HS}`) and
the four processed files `GSE284260_{G3BP1_UT,G3BP1_HS,CTRL,HS}.reproducible_enriched_windows.tsv.gz`. All four
deposited files (downloaded 2026-12-03) match the md5s in `permanent_data/GEO/processed_checksums.txt`.

eCLIP datasets on TSCC:

| Dataset | Raw FASTQs | Processed (Skipper) | In GEO |
|---|---|---|---|
| THP-1 untreated (UT-A/B) and heat shock (HS-A/B), IP + size-matched input, 2 reps each | `/tscc/projects/ps-yeolab4/seqdata/20230828_emilytsao_steven_linked/ET_{IP,IN}_{UT,HS}-{A,B}_*_R{1,2}_001.fastq.gz` | `/tscc/projects/ps-yeolab5/rbp-portal/yeo-group/eclip/Skipper/bb63a25/eric_amanda_g3bp1_20230724/output/` (`reproducible_enriched_windows/G3BP1_{UT,HS}.reproducible_enriched_windows.tsv.gz`) | GSE284260 (embargoed) |
| Primary AML (patients 09, 13, 16) control (crt) and heat shock (HS), IP + input, 3 reps each | `/tscc/projects/ps-yeolab4/seqdata/20240823_Orel_Danielle_Jack/{09,13,16}{crt,HS}_{IP,IN}_*` | Original run output (`/tscc/projects/ps-yeolab5/rbp-portal/user_data/<user>/g3bp1_aml_30-08-2024-13-03-01/`) no longer exists; its md5s survive in `permanent_data/GEO/processed_checksums.txt`, and the deposited GSE284260 copies match them | GSE284260 (embargoed) |

## Contents

| File | What it does | Feeds |
|---|---|---|
| `eclip_skipper/01_thp1/manifest.csv` | Skipper (YeoLab/skipper commit `bb63a25`) manifest for THP-1 G3BP1 eCLIP: experiments `G3BP1_UT` and `G3BP1_HS`, 2 IP + 2 input each, InvRiL19 adapters, R1 only. This is the manifest as run on 2023-08-31 (`output/manifest_orig.csv`) | `G3BP1_{UT,HS}.reproducible_enriched_windows.tsv.gz` (md5 matches the GEO-prepared checksums and the GSE284260 files); Fig 5G; the "10.7-fold increase in 3'UTR association" (Results); THP-1 bound gene sets used in Fig 5H-J, Fig 6G, Supplementary Fig S6A-C, S8E-F (co-author analyses of these files) |
| `eclip_skipper/02_primary_aml/g3bp1_aml-csv` | Skipper manifest for primary AML G3BP1 eCLIP: experiments `HS-30-08-2024-13-02-32` and `CTRL-30-08-2024-13-02-32` (samples `HS`, `CTRL`; Skipper output files are named by experiment and were renamed to `HS.`/`CTRL.` for GEO), 3 IP + 3 input each (patients 16, 13, 09), InvRiL19 input / InvRNA1 IP adapters, R1 only | `HS.` and `CTRL.reproducible_enriched_windows.tsv.gz` (GSE284260 files; md5 matches the checksums of this run's GEO links); Supplementary Fig S7A (confirmed: genes with a `p_max` < 0.05 window, by top feature type, give Control 3'UTR 898 / CDS 3,692 / 5'UTR 478 / other 1,128 and Heat Shock 1,037 / 2,111 / 284 / 609, matching the bar heights); S7B-F (co-author analyses of these files with the AML knockdown RNA-seq) |
| `eclip_skipper/02_primary_aml/g3bp1_aml_30-08-2024-13-03-01.job` | Skipper run configuration for the primary AML run (Skipper 1.99.0, rbp-portal job of 2024-08-30): ENCODE4 protocol, GENCODE v38 partition, STAR `star_2_7_gencode40_sjdb` index, UMI 10 nt, informative read 1, input overdispersion | as above |

### Links to the paper

- Fig 5G "G3BP1 Binding Distribution, THP1 eCLIP (FDR<0.05), Reproducible enriched windows" (3'UTR / CDS / Other).
  Results ("SGs control multiple critical pathways in AML LSCs at the RNA level"): "we found that the majority of
  G3BP1 binding occurred in mRNA CDS and 3'UTRs, and a striking 10.7-fold increase in 3'UTR association took place
  in the SGhigh condition compared to control". Counting windows with `q_max < 0.05` in the THP-1 reproducible
  enriched windows from this run gives UT 1,221 UTR3 / 27,639 windows (4.42%) and HS 15,531 / 32,961 (47.12%);
  47.12 / 4.42 = 10.66, which rounds to 10.7. The plot itself was made by a co-author.
- Methods ("Enhanced Cross-Linking and Immunoprecipitation"): "Reads were then mapped with STAR
  (2.7.10a_alpha_220314)". The THP-1 BAM `@PG` lines give STAR `2.7.10a_alpha_220314` (confirmed). The primary AML
  BAMs are gone; Skipper 1.99.0 runs STAR from the container `howardxu520/skipper:star_2.7.10b`, so that run probably
  used STAR 2.7.10b.
- Methods: "In summary, Skewer was used to trim reads of adapters". THP-1 trim logs give skewer v0.2.2.
- Methods: "IP reads were then compared to size-matched input peaks to calculate enrichment of signal above input
  control (qmax < 0.05)". The Supplementary Fig S7 legend says "Significant RNA interactors were selected at P-max
  <0.05". That is correct for the primary AML panels: S7A is reproduced with `p_max` < 0.05 (with `q_max` < 0.05
  only 3 Control and 0 Heat Shock windows pass). The THP-1 10.7-fold value is reproduced with `q_max`, as the
  Methods state.
- Methods: "Reads were processed using the eCLIP processing pipeline for paired-end data". Both manifests list only
  the R1 FASTQ and Skipper uses read 1 as the informative read (single-end processing of paired-end sequencing).

## Tools and versions (as loaded by the code)

- Skipper commit `bb63a25` (THP-1, 2023-08-31) and Skipper 1.99.0 (primary AML, 2024-08-30), https://github.com/YeoLab/skipper
- skewer 0.2.2, UMICollapse, STAR 2.7.10a_alpha_220314 (THP-1, from BAM `@PG`), samtools 1.16 (sort)
- GENCODE v38 tiled partition (Skipper annotations), STAR index `star_2_7_gencode40_sjdb`, GRCh38 no-alt analysis set

## Co-author analyses (not included)

| Analysis | Co-author(s) | Code |
|---|---|---|
| THP-1 and primary AML shG3BP1 RNA-seq (Trim Galore, STAR 2.7.9a, featureCounts, DESeq2, fgsea) (Fig 5A-E, Supplementary Fig S5A-B) | Hope lab (A. Tajik, S. Jahangiri per GEO contributors) | Not found |
| eCLIP / RNA-seq integration, 3'UTR length, GC and -ΔG/nt analyses (Fig 5G plot, 5H-J; Supplementary Fig S6, S7) | Not stated in the preprint (Hope lab) | Not found |
| ENCODE eCLIP / knockdown comparisons, Jaccard indices (Fig 6G-H; Supplementary Fig S8E-F) | Not stated in the preprint | Not found |
| Public dataset GSEA and correlation analyses (Fig 1E-G, 1J; Supplementary Fig S1, S5E-G) | Hope lab | Not found |
| Proteomics (MaxQuant), BioID (Spectronaut, FragPipe, SAINTexpress, STRING, Cytoscape) (Fig 6A-F; Supplementary Fig S8A-D) | Kislinger lab, Gingras lab | Not found |
| Imaging (CellProfiler, Imagestream) | Hope lab | Not found |
| eCLIP library preparation | Hope lab, K. L. Rothamel, S. Aigner | Wet lab, no code |

## Notes

- Paths refer to TSCC storage (`/projects` and `/tscc/projects/ps-yeolab3`, `ps-yeolab4`, `ps-yeolab5`).
- The THP-1 Skipper run used a per-run `Skipper_config.py` that was not saved; `manifest.csv` is the manifest it read.
  The run's settings are visible in its outputs (e.g. `skewer -x InvRiL19.fasta -r 0.2 -d 0.2 -q 13 -l 20`; STAR
  index `/projects/ps-yeolab4/software/eclip/0.7.1/examples/inputs/star_2_7_gencode40_sjdb/`).
- `g3bp1_aml-csv` and the `.job` file come from the rbp-portal web front end. Personal email addresses (including the
  one in the `WORKDIR` path) are replaced with `user@example.com`. The `REPEAT_BED` path in the `.job` file pointed to
  a co-author's storage and is replaced by a placeholder. Adapter paths (`adapters/...`) are relative to the portal
  user folder.
- The primary AML Skipper output was deleted. A re-run (`g3bp1_aml_30-08-2024-13-03-01-recovered`, 2026-07-01) used
  Skipper 1.100.0 with GENCODE v40 and does not reproduce the GEO-prepared md5s; it is not the published run.
- Later Skipper 1.100 re-runs with differential binding (DIBS) and a 2-replicate AML set (December 2025) are not used
  in the preprint and are not included.
- G3BP1-STAMP, RiboSTAMP (SAILOR, FLARE, pysamstats) and the CLIPper eCLIP run in the project folder are not part of
  the preprint and are not included.
