<div align="center">

<img src="assets/banner.svg" alt="Laura Tamarozzi - Data, Machine Learning and Bioinformatics" width="100%" />

<br/>

<a href="https://www.linkedin.com/in/laura-tamarozzi/"><img src="assets/btn-linkedin.svg" alt="Connect on LinkedIn" height="44" /></a>
<a href="mailto:tamarozzilaura@gmail.com"><img src="assets/btn-email.svg" alt="Send me an email" height="44" /></a>

</div>

<br/>

<div align="center">

**Data Analyst** at b4data &nbsp;·&nbsp; **Bioinformatics researcher** (CNPq) &nbsp;·&nbsp; B.Sc. Computer Science, UEL

Python &nbsp;·&nbsp; SQL &nbsp;·&nbsp; Power BI &nbsp;·&nbsp; DAX &nbsp;·&nbsp; scikit-learn &nbsp;·&nbsp; Spark &nbsp;·&nbsp; Docker

<sub>Open to junior roles in data, ML and R&amp;D &nbsp;·&nbsp; remote preferred &nbsp;·&nbsp; Londrina, PR</sub>

</div>

## About me

I'm Laura, a data analyst and bioinformatics researcher who likes to understand a problem before solving it. At b4data I talk with clients to find out what actually hurts and turn it into dashboards and queries they use every day. In research, I spent over a year teaching a model to recognize transposable elements in a fungus genome, and I learned that how you validate a result matters as much as the result itself.

I learn fast and by doing: Spark, Docker and statistics came from projects I built, not only from courses. I'm looking for a junior role where I can keep studying, work with real data and grow toward research and development.

## Research: from the lab to the thesis defense

**Bioinformatics undergraduate research (CNPq) and thesis, UEL · Sep 2025 to 2026**

Asian soybean rust, caused by *Phakopsora pachyrhizi*, is a major threat to Brazilian agriculture, and about 93% of the fungus genome is made of transposable elements (TEs). My thesis asks: can an interpretable model learn to tell TEs from other genes, and show *why*?

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#F3EBFA','primaryBorderColor':'#B5499F','primaryTextColor':'#3B2A4D','lineColor':'#9D8DD8','fontFamily':'Georgia, serif'}}}%%
flowchart LR
    A[Genome FASTA<br/>isolate K8108] --> B[k-mer analysis<br/>k = 15]
    B --> C[Fisher exact test<br/>+ FDR correction]
    C --> D[Feature engineering<br/>Geno-FE, 301 features<br/>in 7 families]
    D --> E[Anti-leakage sampling<br/>70 / 15 / 15 split]
    E --> F[Random Forest<br/>white-box]
    F --> G[Importance by feature<br/>and by family]
```

| Result | Value |
|---|---|
| Balanced accuracy | **97.70% ± 0.28** (5 independent runs, test set) |
| ROC-AUC | **99.65% ± 0.15** |
| Precision / recall (TE class) | 99.14% / 95.92% |
| Data | 1,958 TEs vs 15,288 control sequences (isolate K8108) |
| k-mer screening | 620,481 k-mers tested, 426,609 strong candidates after Fisher + FDR |
| What drives the model | Sub-k-mers (27.5%), repeat structure (26.6%), observed/expected ratio (26.5%) |
| Hardware | Consumer machine, no GPU, open-source libraries (scikit-learn, Biopython) |

**What I did:** the exploratory k-mer analysis (graph-based frequency subtraction, Fisher's exact test with FDR), the leakage-safe extraction step, and the training and evaluation of the Random Forest. The Geno-FE feature engineering framework was developed by my collaborator Marcos Vinicius Pretti Dias, and I adapted its output to this problem. I also found that some features could correlate with sequence length, a form of data leakage, and handled it with length normalization and separate sequences for background fitting and for feature extraction.

**How to read the numbers:** labels come from an automated annotation pipeline (REPET), so the metrics measure agreement with that annotation, not absolute biological accuracy. The data come from a single isolate. Next steps: test on whole genomes, validate with an expert-curated reference, and test other isolates and fungal species.

**Code:** [classificador-explicavel-te-phakopsora-pachyrhizi](https://github.com/lauratamarozzi/classificador-explicavel-te-phakopsora-pachyrhizi)
**Publication:** a scientific paper based on this research, with my advisors and collaborators, is in preparation.

| People | |
|---|---|
| **Advisor** | Prof. Dr. Daniel dos Santos Kaster (UEL) |
| **Co-advisors** | Prof. Dr. Fabrício Martins Lopes · Prof. Dr. Matheus Henrique Pimenta Zanon (ESALQ/USP) |
| **Collaborators** | Marcos Vinicius Pretti Dias (Geno-FE) · Dra. Francismar C. Marcelino-Guimarães (Embrapa Soja, genomic data) |
| **Examining committee** | Prof. Dr. Daniel dos Santos Kaster · Prof. Dr. Matheus Henrique Pimenta Zanon · Prof. Dr. Evandro Baccarin (UEL) |
| **Funding** | CNPq undergraduate research scholarship |

I presented the work at **EAIC UEL 2026**:

<div align="center">

<a href="assets/EAIC_2026_presentation.mp4">
  <img src="assets/eaic_preview.gif" alt="Laura presenting at EAIC UEL 2026" width="460" />
</a>

</div>

And defended it as my **thesis in Computer Science at UEL**:

<div align="center">

<img src="assets/tcc_defense.jpg" alt="Thesis defense, Computer Science, UEL, 2026" width="620" />

</div>

## Languages and tools

<div align="center">

<img src="assets/languages.svg" alt="Languages in my public repositories" width="100%" />

<br/><br/>

<img src="https://skillicons.dev/icons?i=py,postgres,mysql,java,ts,docker,git,github,jupyter,spark,pandas,numpy,sklearn&theme=light&perline=13" alt="Tech stack icons" />

</div>

## Experience

**Data Analyst · b4data** · *Mar 2026 to present*
- 10+ analytical dashboards in Power BI with advanced DAX: requirements, dimensional modeling, ETL and KPI tracking.
- Daily SQL on PostgreSQL and MySQL: joins over large datasets, metric definition, hypothesis validation.
- Automated manual Excel reports with database integration; I present findings to clients and executives.

**Research Intern, Bioinformatics · UEL** · *Sep 2025 to 2026*
- Reproducible Python pipeline (Biopython, Pandas, scikit-learn) for TE characterization and classification, with public code.

**Front-End Developer · UEL** · *Apr 2025 to Feb 2026*
- Responsive institutional pages in WordPress, with visual standardization and UX care.

## Featured projects

| Project | What it shows |
|---|---|
| **[Explainable TE classifier](https://github.com/lauratamarozzi/classificador-explicavel-te-phakopsora-pachyrhizi)**<br/>Python · scikit-learn · Biopython | My thesis code: k-mer statistics, Fisher + FDR, Random Forest with importance by feature family, fixed seeds and pinned dependencies for reproducibility |
| **[Global Climate Analysis with Spark](https://github.com/lauratamarozzi/climate-spark-sd)**<br/>PySpark · Docker Compose · Parquet · MLlib | ETL over 8.6M temperature records (4.7M after cleaning) on a Spark cluster with 1 master and 2 workers; caching made analytical queries about 34x faster; Parquet output partitioned by country; linear-regression forecast |
| **[Dengue and Sanitation in Paraná](https://github.com/lauratamarozzi/powerbi-ibge-dengue-dashboard)**<br/>Power BI · DAX · SQL | Public IBGE and health data cleaned in SQL, modeled as a star schema, with an interactive dashboard of rankings, KPIs and maps |
| **[Academic Assessment Platform](https://github.com/lauratamarozzi/academic-assessment-platform)**<br/>Java · Spring Boot · React · PostgreSQL | Full-stack system for courses, exams, grading and performance charts, with DAO pattern and explicit SQL (JDBC) |
| **[Maze Solver: A* vs DFS](https://github.com/lauratamarozzi/ai-maze-search-algorithms)**<br/>Python · Pygame | Random maze generation, graph modeling and a performance comparison of search algorithms |

<!--
Descomente quando publicar:

| **[Customer Retention Lab](https://github.com/lauratamarozzi/retention-lab)** (synthetic data)<br/>Python · DuckDB · scikit-learn · MLflow | Behavioral segmentation, churn model with temporal validation, survival analysis, A/B test and policy simulation |
-->

<br/>

<div align="center">

**Open to junior roles in data, machine learning, bioinformatics and R&D.**

<a href="https://www.linkedin.com/in/laura-tamarozzi/"><img src="assets/btn-linkedin.svg" alt="Connect on LinkedIn" height="44" /></a>
<a href="mailto:tamarozzilaura@gmail.com"><img src="assets/btn-email.svg" alt="Send me an email" height="44" /></a>

</div>
