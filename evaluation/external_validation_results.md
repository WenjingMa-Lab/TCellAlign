# External Nomenclature Validation

## Study Information

The following table lists the six studies used in the nomenclature
evaluation.

| ID | Paper | Platform | Release date |
|---|---|---|---|
| 01 | [Targeting ZC3H12C improves T cell persistence and antitumor function in adoptive T cell therapy](https://doi.org/10.64898/2026.04.30.721618) | bioRxiv | 2026-05-02 |
| 02 | [Circulating and brain-resident memory CD8+ T cells seed distinct bystander TRM-like populations in glioblastoma](https://doi.org/10.64898/2026.06.19.733403) | bioRxiv | 2026-06-24 |
| 03 | [Age and CMV are not associated with clinical or immunological response to immune checkpoint blockade](https://doi.org/10.64898/2026.08.04.26359748) | medRxiv | 2026-08-06 |
| 04 | [Molecular adaptations of activated T-cells in an inflammation-associated schizophrenia sub-group](https://doi.org/10.64898/2026.05.22.727194) | bioRxiv | 2026-05-22 |
| 05 | [Common viral infections seed regionally distinct resident memory T cells in the human CNS](https://doi.org/10.64898/2026.09.21.753190) | bioRxiv | 2026-09-27 |
| 06 | [Integration of clinical and T-cell immune profiling to predict early response to CD3xBCMA bispecific antibody immunotherapy in Multiple Myeloma](https://doi.org/10.64898/2026.08.17.743749) | bioRxiv | 2026-08-21 |

## Detailed Mapping Records

The following table provides the original population labels,
curated reference names, initial Mapping Agent outputs,
Judge decisions, and final names after Judge-guided refinement.

Reference names are expressed using the seven nomenclature
components after normalization of CD4/CD8 lineage notation.

| Study ID | Original cell type | Reference name | Mapping | Judge | After Judge + refinement |
|---|---|---|---|---|---|
| 01 | terminally exhausted T cells (TEX-term) | `CD8+ TXt+` | `CD8+ TXt+` | keep | `CD8+ TXt+` |
| 01 | T cell precursor exhausted cells (TPEX) | `CD8+ TXp+` | `CD8+ TXp+` | keep | `CD8+ TXp+` |
| 02 | CD8+ central memory T cells (TCM) | `CD8+ TSM` | `CD8+ TSBM` | revise | `CD8+ TSM` |
| 02 | CD8+ effector memory T cells (TEM) | `CD8+ TDM` | `CD8+ TDBM` | revise | `CD8+ TDM` |
| 02 | Established CD8+ resident memory T cells (TRM; brain or skin) | `CD8+ TDRM` | `CD8+ TDRM` | keep | `CD8+ TDRM` |
| 03 | CD4+ naive T cells (Tnaive) | `CD4+ TUBN` | `CD4+ TUBN` | keep | `CD4+ TUBN` |
| 03 | CD8+ naive T cells (Tnaive) | `CD8+ TUBN` | `CD8+ TUBN` | keep | `CD8+ TUBN` |
| 03 | CD4+ stem cell-like memory T cells (Tscm) | `CD4+ TUBMp` | `CD4+ TUBMp` | keep | `CD4+ TUBMp` |
| 03 | CD8+ stem cell-like memory T cells (Tscm) | `CD8+ TUBMp` | `CD8+ TUBMp` | keep | `CD8+ TUBMp` |
| 03 | CD4+ central memory T cells (Tcm) | `CD4+ TSBM` | `CD4+ TUBM` | revise | `CD4+ TSBM` |
| 03 | CD8+ central memory T cells (Tcm) | `CD8+ TSBM` | `CD8+ TUBM` | revise | `CD8+ TSBM` |
| 03 | CD4+ effector memory RO T cells (TemRO) | `CD4+ TDBM` | `CD4+ TUBM` | revise | `CD4+ TDBM` |
| 03 | CD8+ effector memory RO T cells (TemRO) | `CD8+ TDBM` | `CD8+ TUBM` | revise | `CD8+ TDBM` |
| 03 | CD4+ effector memory cells re-expressing CD45RA (TemRA) | `CD4+ TDBM` | `CD4+ TUBMt` | revise | `CD4+ TDBM` |
| 03 | CD8+ effector memory cells re-expressing CD45RA (TemRA) | `CD8+ TDBM` | `CD8+ TUBMt` | revise | `CD8+ TDBM` |
| 04 | CD4+ naive T cells | `CD4+ TUBN` | `CD4+ TUBN` | keep | `CD4+ TUBN` |
| 04 | CD26+ CD4+ naive T cells | `CD4+ TUBN` | `CD4+ TUBN` | keep | `CD4+ TUBN` |
| 04 | CD4+ memory T cells | `CD4+ TUBM` | `CD4+ TUBM` | keep | `CD4+ TUBM` |
| 04 | CD4+ Tfh1 effector memory T cells | `CD4+ TFH1DBM` | `CD4+ TFH1UBM` | revise | `CD4+ TFH1SBM` |
| 04 | CD4+ Th17 effector memory T cells | `CD4+ TH17DBM` | `CD4+ TH17UBM` | keep | `CD4+ TH17UBM` |
| 04 | CD4+ regulatory effector memory T cells | `CD4+ TregDBM` | `CD4+ TregUBM` | revise | `CD4+ TregUBM` |
| 04 | CD8+ naive T cells | `CD8+ TUBN` | `CD8+ TUBN` | keep | `CD8+ TUBN` |
| 04 | CD8+ memory cytotoxic-1 T cells | `CD8+ TC1UBM` | `CD8+ TC1UBM` | keep | `CD8+ TC1UBM` |
| 04 | CD8+ terminally activated NKT-like effector T cells | `CD8+ TC1UBAt` | `CD8+ TC1UBAt` | keep | `CD8+ TC1UBAt` |
| 04 | CD161+ CD8+ terminally activated NKT-like effector T cells | `CD8+ TC1UBAt` | `CD8+ TC1UBAt` | keep | `CD8+ TC1UBAt` |
| 04 | CD8+ memory precursor NKT-like effector cytotoxic-1 T cells | `CD8+ TC1UBAp` | `CD8+ TC1UBAp` | keep | `CD8+ TC1UBAp` |
| 04 | Ki67+ CD8+ proliferating terminally activated NKT-like effector cytotoxic-1 T cells | `CD8+ TC1UBAt` | `CD8+ TC1UBAt` | keep | `CD8+ TC1UBAt` |
| 04 | CD8+ MAIT-like cytotoxic-17 effector memory T cells | `CD8+ TC17DBM` | `CD8+ TC17UBM` | keep | `CD8+ TC17UBM` |
| 05 | circulating (TCIRC) | `TS` | `TSB` | revise | `TS` |
| 05 | tissue resident (TRM) | `TDRM` | `TDRM` | keep | `TDRM` |
| 05 | Central memory cells (TCM) | `TSM` | `TSM` | keep | `TSM` |
| 05 | Effector memory cells (TEM) | `TDM` | `TDM` | keep | `TDM` |
| 05 | TEMRA cells | `TDM` | `TDMt` | keep | `TDMt` |
| 06 | CD8 naïve | `CD8+ TSN` | `CD8+ TSN` | keep | `CD8+ TSN` |
| 06 | CD8 exhausted | `CD8+ TX` | `CD8+ TX+` | keep | `CD8+ TX+` |
| 06 | CD8 effector / memory | `CD8+ TM` | `CD8+ TM` | keep | `CD8+ TM` |
| 06 | CD8 senescent / senescent memory | `CD8+ TCTLM` | `CD8+ TCTLM` | revise | `CD8+ TCTLMt` |
| 06 | CD4 naïve | `CD4+ TSN` | `CD4+ TSN` | keep | `CD4+ TSN` |
| 06 | CD4 exhausted | `CD4+ TX` | `CD4+ TX+` | keep | `CD4+ TX+` |
| 06 | CD4 effector / memory | `CD4+ TM` | `CD4+ TM` | keep | `CD4+ TM` |
| 06 | CD4 senescent / senescent memory | `CD4+ TM` | `CD4+ TCTLM` | revise | `CD4+ TM` |
