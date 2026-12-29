## Hi, I'm Hadeeul Islam 

Animal Husbandry Undergraduate | Aspiring Researcher in Quantitative Genetics

I am an undergraduate student of Animal Husbandry at Bangladesh Agricultural University, Bangladesh.

My academic interests lie at the intersection of Animal Breeding, Quantitative Genetics, and Computational Biology. I am interested in applying statistical and computational approaches to genetic evaluation and livestock improvement.

## Research Interests

- Quantitative Genetics
- Animal Breeding and Genetic Evaluation
- Genomic Selection
- Breeding Value Estimation
- Computational Animal Breeding

## Programming & Tools

- Languages: Fortran, R , python(Basic)
- Genetic Evaluation software:renumf90,BLUPF90
- Genetic Simulation: AlphaSimR(package of R)

## Featured Research & Computational Projects

### 1. Large-Scale Pedigree Analysis & NRM Construction Software (Fortran)
A high-performance computational tool built in **Fortran** for constructing relationship matrices from large livestock pedigrees using sparse-matrix algorithms.
* **Direct & Inverse NRM:** Automated construction of both the direct Numerator Relationship Matrix ($\mathbf{A}$) and Henderson's Inverse ($\mathbf{A}^{-1}$) directly from pedigree files.
* **Sparse Matrix Optimization:** Implemented hash-map indexing and sparse triplet storage to bypass dense matrix memory bottlenecks, processing **180,000+ animals in ~2 minutes 13 seconds**.
* **Automated Export:** Generates dense matrices for small verification pedigrees ($\le 100$ animals) and sparse coordinate files ready for Mixed Model Equations (MME).
* 🔗 **Repository:** [NRM_Construction_tool](https://github.com/hadeeul/Fortran-based-NRM-construction-tool)

---

### 2. Multi-Generation Breeding Simulation: Phenotypic Selection vs. Random Mating (AlphaSimR)
A stochastic breeding simulation in **R (AlphaSimR)** evaluating genetic progress for Average Daily Gain (ADG) in Black Bengal goats under different selection schemes.
* **Paired Simulation Design:** Modeled a multi-generation population originating from a shared random-mating burn-in baseline to compare **Phenotypic Selection** against **Random Mating** across 20 replicated runs.
* **Quantitative Trait Modeling:** Simulated phenotypes incorporating additive genetic, maternal common environmental, sex, and residual effects.
* **Automated Reporting & Visualization:** Generated automated generation-wise summary statistics (CSV) and comparative genetic trend plots using `dplyr` and `ggplot2`.
* 🔗 **Repository:** [Phenotypic_vs_random_selection](https://github.com/hadeeul/AlphasimR_Phenotypic_vs_random_selection)

---

### 3. Impact of Multi-Generation PBLUP Selection on Variance Components (AlphaSimR & BLUPF90+)
An end-to-end automated genetic evaluation pipeline integrating **AlphaSimR** with **BLUPF90+**, **RENUMF90**, and **AIREML90** to examine selection-induced bias in variance components.
* **Two-Way R & BLUPF90+ Pipeline:** Automated data preparation in R, pedigree renumbering (`RENUMF90`), and EBV prediction (`BLUPF90+`) via system calls across 10 generations (3 random-mating burn-in + 7 PBLUP-selected generations) and 20 replicates.
* **BLUP-Based Selection & Tracking:** Parsed Estimated Breeding Values (EBVs) back into R at every generation for animal ranking and selective mating, tracking phenotypic and genetic progress over time.
* **Variance Component Estimation (AI-REML):** Executed `AIREML90` (`OPTION method VCE`) at Generation 10 to evaluate how directional PBLUP selection alters additive genetic, maternal common environmental, and residual variance components.
* 🔗 **Repository:** [Impact_of_selection_on_variance_components](https://github.com/hadeeul/Simulating_effect_of_ebv_based_selection_on_variance_components-AlphasimR-Blupf90)

## Current Focus

- Developing computational skills in quantitative genetics.
- Learning advanced statistical and genetic evaluation methods.
- Exploring international research opportunities in animal breeding.

## Connect With Me

- Email: hadee.2203152@bau.edu.bd
- GitHub: https://github.com/hadeeul

