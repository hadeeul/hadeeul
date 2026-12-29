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

## 🧬 Featured Research & Computational Projects

### 1. Large-Scale Pedigree Analysis & NRM Construction Software (Fortran)
A high-performance computational tool built in **Fortran** for constructing relationship matrices from large livestock pedigrees using sparse-matrix algorithms.
* **Direct & Inverse NRM:** Automated construction of both the direct Numerator Relationship Matrix ($\mathbf{A}$) and Henderson's Inverse ($\mathbf{A}^{-1}$) directly from pedigree files.
* **Sparse Matrix Optimization:** Implemented hash-map indexing and sparse triplet storage to bypass dense matrix memory bottlenecks, processing **180,000+ animals in ~2 minutes 13 seconds**.
* **Automated Export:** Generates dense matrices for small verification pedigrees ($\le 100$ animals) and sparse coordinate files ready for Mixed Model Equations (MME).
* 🔗 **Repository:** [NRM_HADEEUL](https://github.com/hadeeul/NRM_HADEEUL)

---

### 2. Multi-Generation Breeding Simulation & Genetic Evaluation Pipeline (R, AlphaSimR & BLUPF90+)
An automated end-to-end quantitative genetics pipeline evaluating genetic progress and variance component bias across multiple selection strategies in Black Bengal goats.
* **Multi-Generation Stochastic Simulation:** Modeled 10 generations of breeding in **AlphaSimR** (3 random-mating burn-in generations followed by 7 selection generations) incorporating additive genetic and maternal common environmental effects across 20 replicates.
* **Selection & Genetic Progress Evaluation:** Compared genetic gain and inbreeding trends across **Random Mating**, **Phenotypic Selection**, and **PBLUP-based EBV Selection**.
* **Automated BLUPF90+ Integration:** Built a two-way data pipeline in **R** to format pedigrees/phenotypes, execute `RENUMF90`, `BLUPF90+`, and `AIREML90` via system calls across 140 generation folders, and parse EBVs back into R for animal ranking and mating.
* 🔗 **Repositories:** [Impact_of_selection_on_variance_components](https://github.com/hadeeul/Impact_of_selection_on_variance_components) | [Phenotypic_vs_random_selection](https://github.com/hadeeul/Phenotypic_vs_random_selection)

## Current Focus

- Developing computational skills in quantitative genetics.
- Learning advanced statistical and genetic evaluation methods.
- Exploring international research opportunities in animal breeding.

## Connect With Me

- Email: hadee.2203152@bau.edu.bd
- GitHub: https://github.com/hadeeul

