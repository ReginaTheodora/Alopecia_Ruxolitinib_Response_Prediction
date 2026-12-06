# Predicting Ruxolitinib Response in Alopecia Areata 🧬

Can a patient's skin **gene expression before treatment** predict whether they will respond to **Ruxolitinib**?

DATA3888 Data Science Capstone (Biomedical stream), Group 22, University of Sydney, 2026.

![Project overview](Report/figures/overview-final.png)

---

## 📌 Summary

**Alopecia areata** is an autoimmune condition that causes hair loss, and patients respond very differently to treatment. **Ruxolitinib** is a JAK1/2 inhibitor used off-label for alopecia areata, but it can have side effects and its benefit is uncertain.

We built an exploratory machine learning pipeline that predicts treatment response from baseline (pre-treatment) skin gene expression, and an interactive **Shiny app** that presents the prediction as a response tool.

**Key result:** an 8-gene signature (**Variance 8 mixed-effects model**) reached a **ROC AUC of 0.852** under nested leave-one-out cross-validation, with **sensitivity 1.00** and **specificity 0.67**.

> ⚠️ This is an exploratory research prototype, not a clinical tool. The labelled cohort is small (12 patients), so results need validation on larger datasets.

---

## 📊 Data

Two public microarray datasets from [NCBI GEO](https://www.ncbi.nlm.nih.gov/geo/), both on the **Affymetrix GPL570** platform (54,675 shared probes):

| Dataset | Samples | Used for |
| --- | --- | --- |
| [GSE80342](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE80342) | 31 | **Model training:** 12 labelled baseline samples (9 responders, 3 non-responders) from a 12-week Ruxolitinib study |
| [GSE58573](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE58573) | 7 | **External check:** paired week 0 and week 12 patients, plus healthy controls |

Dataset selection is documented in a **PRISMA diagram** ([view](Report/figures/prisma-final-hd.png)).

---

## ⚙️ Pipeline

1. **Data acquisition:** downloaded both datasets from GEO with `GEOquery`
2. **Harmonisation:** mapped different metadata formats into one shared schema (patient, timepoint, treatment, response, batch), fixed label errors, and merged the 38 samples on shared probes
3. **Batch correction:** used **PCA** to show the samples clustered by study, then applied **ComBat** (study as batch, treatment status preserved)
4. **Feature selection:** compared 4 methods (**variance ranking, t-test, limma, LASSO**) at 6 gene-set sizes (2 to 20 genes), giving **24 model configurations**
5. **Modelling:** combined the selected genes into a single signature score, then fitted a **mixed-effects logistic regression** with RNA batch as a random effect and class-balanced weights
6. **Evaluation:** **nested leave-one-out cross-validation**, re-running feature selection inside every fold to avoid data leakage, scored with ROC AUC, sensitivity, specificity and the Youden index
7. **External check:** applied the final signature to GSE58573. Both treated patients moved toward the healthy-control range after 12 weeks.

| Batch correction (PCA before and after ComBat) | Model performance (AUC by method) |
| --- | --- |
| ![PCA](Report/figures/pca-pre-post-combat.png) | ![AUC](Report/figures/auc-plot.png) |

**Why Variance 8?** Limma 20 scored higher, but perfect performance from 20 genes on 12 samples strongly suggests overfitting. Variance 2 relied on a sex-linked gene. Variance 8 kept strong performance with a more biologically plausible signature (sex-chromosome and hair-shaft keratin-associated genes).

---

## 🖥️ Shiny app: Ruxolitinib Response Tool

![Shiny app](Report/figures/shiny.png)

- Select an existing patient, or enter a new patient's gene expression values manually
- Get a predicted response with a confidence output
- See boxplots for each of the 8 signature genes, with the current patient highlighted against responders and non-responders

---

## 🛠️ Tech stack

`R` `Quarto` `Shiny` `bslib` `Bioconductor` `GEOquery` `limma` `sva (ComBat)` `glmnet (LASSO)` `lme4` `pROC` `tidyverse` `ggplot2`

---

## 📁 Repository structure

```
├── Report/
│   ├── ReportDraft_Biomed22.qmd     # Final report (Quarto source)
│   ├── ReportDraft_Biomed22.html    # Rendered report, open in a browser
│   └── figures/                     # Overview, PRISMA, PCA, AUC, Shiny and appendix figures
├── Workflow/
│   ├── Dataset_Workflow.qmd         # Full analysis pipeline: harmonisation → ComBat → feature selection → modelling → evaluation
│   ├── Dataset_Workflow.html        # Rendered workflow
│   └── drafts/                      # Earlier exploration (dataset info, mixed-effects experiments)
├── Shiny/
│   ├── Shiny.qmd                    # Shiny app code
│   └── Structure.md                 # App design notes
└── DATA3888.Rproj
```

---

## ▶️ How to run

1. Open `DATA3888.Rproj` in **RStudio**
2. Install the packages:
```r
   install.packages(c("BiocManager", "shiny", "bslib", "DT", "tidyverse", "glmnet", "lme4", "pROC"))
   BiocManager::install(c("GEOquery", "Biobase", "limma", "sva"))
```
3. **Analysis:** open `Workflow/Dataset_Workflow.qmd` and click **Render**. The GEO datasets download automatically the first time and are cached in `rds_cache/`.
4. **Shiny app:** open `Shiny/Shiny.qmd` and run all chunks (**Run → Run All**). The app launches at the end.

To read the results without running anything, open `Report/ReportDraft_Biomed22.html` in your browser.

---

## 🙋‍♀️ My contributions

- Designed and built the **project overview diagram** summarising the full workflow
- Designed and built the **PRISMA diagram** documenting dataset selection
- Helped outline the final report

---

## 👥 Team

Anika Bahuguna, Chulong Wen, Fiona Zhu, Natsu Lu, Regina Theodora and Sameen Islam.

Full contribution statements are in the final report.
