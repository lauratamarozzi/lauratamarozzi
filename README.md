<div align="center">

<img src="assets/banner.svg" alt="Laura Tamarozzi - Data, Machine Learning and Bioinformatics" width="100%" />

<br/>

<a href="https://www.linkedin.com/in/laura-tamarozzi/"><img src="assets/btn-linkedin.svg" alt="Connect on LinkedIn" height="44" /></a>
<a href="mailto:tamarozzilaura@gmail.com"><img src="assets/btn-email.svg" alt="Send me an email" height="44" /></a>

</div>

<br/>

## At a glance

| | |
|---|---|
| **Looking for** | Junior roles in data, machine learning, bioinformatics or R&D (remote preferred) |
| **Currently** | Data Analyst at b4data (since Mar 2026) |
| **Education** | B.Sc. Computer Science, UEL. Thesis defended Nov 2026 |
| **Core stack** | Python, SQL (PostgreSQL, MySQL), Power BI and DAX, scikit-learn, Spark, Docker |
| **Languages** | Portuguese (native), English (advanced technical reading), Japanese (basic) |
| **Based in** | Londrina, PR, Brazil |

## About me

I'm curious, expressive and a little obsessive about details. I like sitting with the people who live with a problem, understanding what actually hurts, and turning it into something they use: a dashboard, a query, a model.

By day I build analytics for business teams, with 10+ Power BI dashboards delivered end to end. In research, I teach a classifier to recognize pieces of a fungus genome, and I care as much about how to validate it as about the model itself.

<div align="center">

<img src="https://skillicons.dev/icons?i=py,postgres,mysql,java,ts,docker,git,github,jupyter,spark,pandas,numpy,sklearn&theme=light&perline=13" alt="Tech stack icons" />

</div>

## Research: from the lab to the thesis defense

**Undergraduate research (CNPq), UEL · Sep 2025 to Nov 2026**

It started with a question: can a model learn to recognize **transposable elements (TEs)** in *Phakopsora pachyrhizi*, the fungus behind Asian soybean rust? I worked with genomic data from Embrapa Soja to find out.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#F3EBFA','primaryBorderColor':'#B5499F','primaryTextColor':'#3B2A4D','lineColor':'#9D8DD8','fontFamily':'Georgia, serif'}}}%%
flowchart LR
    A[Genome FASTA<br/>isolate K8108] --> B[k-mer extraction<br/>k = 15]
    B --> C[Fisher exact test<br/>+ FDR correction]
    C --> D[Feature engineering<br/>Geno-FE, 7 families]
    D --> E[Anti-leakage split<br/>70 / 15 / 15]
    E --> F[Random Forest<br/>white-box]
    F --> G[Feature importance<br/>+ discriminative k-mers]
```

The result: a white-box Random Forest with **97.7% ± 0.3 balanced accuracy** and **99.65% ROC-AUC** over 5 independent runs (1,958 TEs vs 15,288 control sequences, 426,609 k-mers retained after Fisher + FDR). Along the way I found a data leakage caused by sequence length and fixed it: repeat-family importance dropped from 45% to 27%. Everything ran on a standard machine, no GPU.

Metrics measure agreement with the automatic REPET/LTRharvest annotation. My part: the leakage-safe extraction module, classifier training and evaluation, and the exploratory k-mer analysis. The Geno-FE framework was built by my collaborator Marcos Vinicius Pretti Dias.

I presented the work at **EAIC UEL 2026**:

<div align="center">

<a href="assets/EAIC_2026_presentation.mp4">
  <img src="assets/eaic_preview.gif" alt="Laura presenting at EAIC UEL 2026" width="460" />
</a>
<br/>
<sub>Click for the full presentation (muted).</sub>

</div>

And defended it as my **thesis in Computer Science at UEL, in November 2026**:

<div align="center">

<img src="assets/tcc_defense.jpg" alt="Thesis defense, Computer Science, UEL, Nov 2026" width="620" />

</div>

A paper with Embrapa Soja is in preparation, so data and thesis code are not public yet.

## Experience

**Data Analyst · b4data** · *Mar 2026 to present*
- 10+ analytical dashboards in Power BI with advanced DAX: requirements, dimensional modeling, ETL and KPI tracking.
- Daily SQL on PostgreSQL and MySQL: joins over large datasets, metric definition, hypothesis validation.
- Automated manual Excel reports with database integration; I present findings to clients and executives.

**Research Intern, Bioinformatics · UEL** · *Sep 2025 to Nov 2026*
- Reproducible Python pipeline (Biopython, Pandas, scikit-learn) for TE characterization and classification.

**Front-End Developer · UEL** · *Apr 2025 to Feb 2026*
- Responsive institutional pages in WordPress, with visual standardization and UX care.

## Featured projects

| Sanitation and Dengue in Paraná | Climate Data ETL |
|---|---|
| End-to-end analysis relating sanitation infrastructure to dengue cases across Paraná municipalities. | Distributed ETL for large-scale climate data on a Spark cluster (1 master + 2 workers) in Docker. |
| **Data:** IBGE and SUS public datasets | **Stack:** Python, Apache Spark, Docker |
| **Process:** ETL, cleaning, dimensional modeling, interactive Power BI dashboard | **Focus:** scalable ingestion, transformation and reproducible environments |
| [Repository](https://github.com/lauratamarozzi/powerbi-ibge-dengue-dashboard) | [Repository](https://github.com/lauratamarozzi/climate-spark-sd) |

<!--
Descomente quando publicar:

**Customer Retention Lab (synthetic data):** behavioral segmentation, churn model with temporal validation, survival analysis, A/B test and policy simulation. Python, DuckDB, scikit-learn, MLflow, GitHub Actions. [Repository](https://github.com/lauratamarozzi/retention-lab)
-->

<br/>

<div align="center">

**Open to junior roles in data, machine learning, bioinformatics and R&D.**

<a href="https://www.linkedin.com/in/laura-tamarozzi/"><img src="assets/btn-linkedin.svg" alt="Connect on LinkedIn" height="44" /></a>
<a href="mailto:tamarozzilaura@gmail.com"><img src="assets/btn-email.svg" alt="Send me an email" height="44" /></a>

</div>
