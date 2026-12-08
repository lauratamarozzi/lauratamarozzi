<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F4E79,100:2E8B57&height=170&section=header&text=Laura%20Tamarozzi&fontColor=ffffff&fontSize=44&fontAlignY=38&desc=Data%20%C2%B7%20Machine%20Learning%20%C2%B7%20Bioinformatics&descAlignY=60&descSize=16" alt="Laura Tamarozzi banner" />

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1200&color=2E8B57&center=true&vCenter=true&width=620&lines=Data+Analyst+%40+b4data;Bioinformatics+research+%40+UEL;Turning+messy+data+into+decisions;Open+to+junior+roles+in+data%2C+ML+and+R%26D)](https://github.com/lauratamarozzi)

Londrina, PR (open to remote)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/laura-tamarozzi/)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:tamarozzilaura@gmail.com)

</div>

---

## About

Computer Science at UEL (graduating Dec 2026), working as a **Data Analyst** and researching **bioinformatics** with machine learning. I like problems where the data is large, noisy and the question is not yet well defined, and I am careful about the details that make results trustworthy: leakage, validation, reproducibility.

| | |
|---|---|
| **At work** | 10+ Power BI dashboards built end to end (requirements, dimensional modeling, ETL, DAX, KPIs) for Operations, Finance, Sales and HR, plus daily SQL on PostgreSQL and MySQL. |
| **In research** | CNPq-funded undergraduate research (IC) on transposable elements of the soybean rust fungus, with data from Embrapa Soja. |
| **How I work** | I talk to clients to understand the real pain, validate data before reporting it, and explain results to non-technical people. |
| **Studying now** | Customer segmentation, churn and experimentation (A/B testing, causal inference), BigQuery, Databricks, Docker. |

---

## Languages and Tools

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=for-the-badge&logo=postgresql&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

<div align="center">

<a href="https://github.com/lauratamarozzi">
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=lauratamarozzi&layout=compact&hide_border=true&bg_color=0D1117&title_color=2E8B57&text_color=C9D1D9&langs_count=8" alt="Most used languages" />
</a>
<a href="https://github.com/lauratamarozzi">
  <img height="170" src="https://github-readme-stats.vercel.app/api/?username=lauratamarozzi&show_icons=true&hide_border=true&bg_color=0D1117&title_color=2E8B57&icon_color=2E8B57&text_color=C9D1D9" alt="GitHub stats" />
</a>

</div>

---

## Bioinformatics Research

**Undergraduate research (IC, CNPq) and thesis, UEL, Sep 2025 to present.**
Classification of **transposable elements (TEs)** in *Phakopsora pachyrhizi* (Asian soybean rust), working with Embrapa Soja genomic data.

```mermaid
flowchart LR
    A[Genome FASTA<br/>isolate K8108] --> B[k-mer extraction<br/>k = 15]
    B --> C[Fisher exact test<br/>+ FDR correction]
    C --> D[Feature engineering<br/>Geno-FE, 7 families]
    D --> E[Anti-leakage split<br/>70 / 15 / 15]
    E --> F[Random Forest<br/>white-box]
    F --> G[Feature importance<br/>+ discriminative k-mers]
```

| Result | Value |
|---|---|
| Balanced accuracy | **97.7% ± 0.3** (5 independent runs) |
| ROC-AUC | **99.65%** |
| Data | 1,958 TEs vs 15,288 control sequences |
| k-mers | 620,481 observed, 426,609 retained after Fisher + FDR |
| Leakage fix | Sequence-length shortcut found and removed; repeat-family importance dropped from 45% to 27% |
| Hardware | Standard machine, no GPU |

Metrics measure agreement with the automatic REPET/LTRharvest annotation. My part: the leakage-safe extraction module, the training and evaluation of the classifier, and the exploratory k-mer analysis. The Geno-FE framework belongs to my collaborator, Marcos Vinicius Pretti Dias. A paper is in preparation, and the work was presented at EAIC 2026.

<sub>Data and thesis code are not public while the paper is in preparation.</sub>

---

## Experience

**Data Analyst, b4data** · *Mar 2026 to present*
- 10+ analytical dashboards in Power BI with advanced DAX: requirements, dimensional modeling, ETL and KPI tracking.
- Daily SQL on PostgreSQL and MySQL: joins over large datasets, metric definition and hypothesis validation.
- Automated manual Excel reports with database integration; I present findings to clients and executives.

**Research Intern, Bioinformatics, UEL** · *Sep 2025 to present*
- Reproducible Python pipeline (Biopython, Pandas, Scikit-Learn) for TE characterization and classification, as described above.

**Front-End Developer, UEL** · *Apr 2025 to Feb 2026*
- Responsive institutional pages in WordPress, with visual standardization and UX care.

---

## Featured Projects

<div align="center">

<a href="https://github.com/lauratamarozzi/powerbi-ibge-dengue-dashboard">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=lauratamarozzi&repo=powerbi-ibge-dengue-dashboard&hide_border=true&bg_color=0D1117&title_color=2E8B57&text_color=C9D1D9" alt="powerbi-ibge-dengue-dashboard" />
</a>
<a href="https://github.com/lauratamarozzi/climate-spark-sd">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=lauratamarozzi&repo=climate-spark-sd&hide_border=true&bg_color=0D1117&title_color=2E8B57&text_color=C9D1D9" alt="climate-spark-sd" />
</a>

</div>

### Sanitation and Dengue in Paraná
End-to-end analysis relating sanitation infrastructure to dengue cases across Paraná municipalities.
**Data:** IBGE and SUS public datasets · **Process:** ETL, cleaning, dimensional modeling, exploratory analysis, interactive Power BI dashboard · **Output:** KPIs and insights on how sanitation gaps relate to dengue spread.
[Repository](https://github.com/lauratamarozzi/powerbi-ibge-dengue-dashboard)

### Climate Data ETL: Apache Spark + Docker
Distributed ETL for large-scale climate data on a Spark cluster (1 master + 2 workers) orchestrated with Docker, with reproducible environments.
**Stack:** Python · Apache Spark · Docker · **Focus:** scalable ingestion, transformation and structured storage.
[Repository](https://github.com/lauratamarozzi/climate-spark-sd)

<!--
Descomente quando publicar:

### Customer Retention Lab (synthetic data)
Behavioral segmentation, churn model with temporal validation, survival analysis, A/B test and policy simulation on a synthetic marketplace dataset. All data is generated by the repository's own script.
**Stack:** Python · DuckDB · scikit-learn · MLflow · GitHub Actions
[Repository](https://github.com/lauratamarozzi/retention-lab)
-->

---

## Beyond the Code

<!-- Preencha com o que quiser mostrar: -->
- Studying Japanese (basic) and technical English.
- Based in Londrina, PR.
- Always looking for a reason to open a dataset.

> "Good analysis is mostly knowing what to distrust." 

---

<div align="center">

**Open to junior roles in data, machine learning, bioinformatics and R&D.**
Let's talk: [LinkedIn](https://www.linkedin.com/in/laura-tamarozzi/) · [tamarozzilaura@gmail.com](mailto:tamarozzilaura@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F4E79,100:2E8B57&height=90&section=footer" alt="footer" />

</div>
