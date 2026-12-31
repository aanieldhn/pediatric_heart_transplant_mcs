# Loss of Acuity-Based Priority in U.S. Pediatric Heart Transplantation

This repository contains all statistical code used in the manuscript **“Loss of Acuity-Based Priority in U.S. Pediatric Heart Transplantation,”** published in *JACC: Heart Failure*. All analyses, figures, and tables presented in the manuscript and supplementary materials can be reproduced using the files provided in this repository.

## Data Availability

All analyses were conducted using the 2026 Q2 release of the Organ Procurement and Transplantation Network (OPTN) Standard Transplant Analysis and Research (STAR) files, which can be requested through the [OPTN data request portal](https://www.hrsa.gov/net/optn?base=hrsa&path=/data/view-data-reports/request-data).

Researchers will also require access to `ptr_hrhl.sas7bdat`, a supplemental OPTN file containing donor heart match runs. Access to these data requires prior institutional review board (IRB) approval and a data use agreement with the OPTN.

## Instructions for Reproducing the Analyses

Run the following files in sequence.

1. **`pediatric_heart_tx_mcs.Rmd`**  
   Constructs the primary study cohort and generates the Central Illustration, Figures 1–3, Table 1, Supplemental Figures S1–S5, and Supplemental Tables S5–S12.

2. **`match_run_analysis.Rmd`**  
   Performs the match run analysis evaluating a hypothetical four-status allocation system that assigns higher priority to candidates supported by venoarterial extracorporeal membrane oxygenation (VA-ECMO) or mechanical ventilation. This file generates Figure 4 and Supplemental Table S13.

3. **`Supplemental Tables.R`**  
   Generates Supplemental Tables S1–S4.
