<a href="https://bellaazharr.github.io/"><img src="header.svg" width="100%" alt="Ain Nurnabila, data engineer in progress" /></a>

<div align="center">

<a href="https://bellaazharr.github.io/"><img src="https://img.shields.io/badge/E--PORTFOLIO-ENTER-00E5B0?style=for-the-badge&labelColor=0d0717&logo=googlechrome&logoColor=00E5B0" /></a>
<a href="https://www.linkedin.com/in/ainnurnabila/"><img src="https://img.shields.io/badge/LINKEDIN-CONNECT-ff4fd8?style=for-the-badge&labelColor=0d0717&logo=linkedin&logoColor=ff4fd8" /></a>
<a href="mailto:bellaaazharr28@gmail.com"><img src="https://img.shields.io/badge/EMAIL-TRANSMIT-00E5B0?style=for-the-badge&labelColor=0d0717&logo=gmail&logoColor=00E5B0" /></a>

</div>

<img src="terminal.svg" width="100%" alt="terminal intro" />

<img src="t-about.svg" width="100%" alt="01 about me" />

Hi, I'm Bella. My favourite part of any project is the messy middle, when the data is all over the place and nobody's sure yet what shape it should be in.

Two moments that taught me the most so far:

- A web scraper whose HTML parser broke on a live site. The fix wasn't more parsing code, it was finding the internal API the site was already using.
- A loan & savings system for Koperasi KADA Kelantan. Splitting loans and savings into two separate modules made each one easier to test, and easier for the client to trust.

Most of what I build comes back to one question: *how much structure does this data actually need?*

<img src="t-missions.svg" width="100%" alt="02 mission log" />

<a href="https://bellaazharr.github.io/"><img src="missions.svg" width="100%" alt="projects" /></a>

<details>
<summary><b>⟢ peek inside the flight price pipeline</b> <sub>(click to expand)</sub></summary>

<br/>

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'fontFamily':'monospace', 'lineColor':'#00E5B0'}}}%%
flowchart LR
    K1["Kaggle<br/>flight prices"]:::src --> B
    K2["Kaggle<br/>US flight delays"]:::src --> B
    OM["Open-Meteo<br/>weather API"]:::src --> B
    B[("Bronze<br/>raw")]:::bronze --> S[("Silver<br/>cleaned")]:::silver
    S --> G[("Gold<br/>aggregates")]:::gold
    G --> C[("Curated<br/>enriched")]:::cur
    C --> RF{{"Random Forest<br/>vs linear baseline"}}:::ml
    RF --> PB["Power BI<br/>dashboard"]:::out

    classDef src fill:#1b1b3a,stroke:#6c63ff,color:#fff
    classDef bronze fill:#3a2414,stroke:#cd7f32,color:#fff
    classDef silver fill:#2a2f36,stroke:#c0c0c0,color:#fff
    classDef gold fill:#3a3212,stroke:#ffd700,color:#fff
    classDef cur fill:#0f2e2a,stroke:#00E5B0,color:#fff
    classDef ml fill:#302b63,stroke:#ff4fd8,color:#fff
    classDef out fill:#3a2e05,stroke:#F2C811,color:#fff
```

</details>

<details>
<summary><b>⟢ peek inside the malaysia open data fuel pipeline</b> <sub>(click to expand · <a href="https://malaysia-fuel-prices.streamlit.app/">live dashboard</a>)</sub></summary>

<br/>

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'fontFamily':'monospace', 'lineColor':'#00E5B0'}}}%%
flowchart LR
    API["data.gov.my<br/>fuelprice API"]:::src --> B[("Bronze<br/>raw.fuelprice")]:::bronze
    B -->|dbt| S[("Silver<br/>stg_fuelprice")]:::silver
    S -->|dbt| G1[("Gold<br/>fct_fuel_prices_weekly")]:::gold
    S -->|dbt| G2[("Gold<br/>mart_fuel_monthly")]:::gold
    G1 --> ST["Streamlit<br/>live dashboard"]:::out
    G2 --> ST
    GA["GitHub Actions<br/>daily 9am MYT"]:::ml -.triggers.-> API

    classDef src fill:#1b1b3a,stroke:#6c63ff,color:#fff
    classDef bronze fill:#3a2414,stroke:#cd7f32,color:#fff
    classDef silver fill:#2a2f36,stroke:#c0c0c0,color:#fff
    classDef gold fill:#3a3212,stroke:#ffd700,color:#fff
    classDef ml fill:#302b63,stroke:#ff4fd8,color:#fff
    classDef out fill:#0f2e2a,stroke:#00E5B0,color:#fff
```

</details>

<img src="t-stack.svg" width="100%" alt="03 toolkit" />

<img src="stack.svg" width="100%" alt="toolkit" />

<img src="t-edu.svg" width="100%" alt="04 education and certs" />

**Universiti Teknologi Malaysia (UTM)**<br/>
Bachelor of Computer Science (Data Engineering) with Honours<br/>
`2023 - PRESENT` `YEAR 4` `CGPA 3.39`

**Kolej MARA Kuala Nerang, Kedah (KMKN)**<br/>
Engineering<br/>
`2022 - 2023` `CGPA 3.97`

<sub>📄 Formal resume (PDF): <a href="https://bellaazharr.github.io/">bellaazharr.github.io</a> → Resume → Download PDF</sub>

<details open>
<summary><b>⟢ certifications unlocked</b> <sub>(19)</sub></summary>
<br/>

- [x] Snowflake: Intro to Snowflake for Devs, Data Scientists, Data Engineers — *Nov 2026* · [`YLCOXG0FO48G`](https://www.coursera.org/account/accomplishments/records/YLCOXG0FO48G)
- [x] DeepLearning.AI & AWS: Data Storage and Queries — *Nov 2026* · [`Z99BYN1TSB4C`](https://www.coursera.org/account/accomplishments/records/Z99BYN1TSB4C)
- [x] Microsoft: SQL Foundations — *Nov 2026* · [`FP5WTAVDIBOW`](https://www.coursera.org/account/accomplishments/records/FP5WTAVDIBOW)
- [x] DeepLearning.AI & AWS: Source Systems, Data Ingestion, and Pipelines — *Nov 2026* · [`M5GPQJ6WYMLB`](https://www.coursera.org/account/accomplishments/records/M5GPQJ6WYMLB)
- [x] Duke University: Programming Fundamentals — *Nov 2026* · [`XX722RPT77FH`](https://www.coursera.org/account/accomplishments/records/XX722RPT77FH)
- [x] DeepLearning.AI & AWS: Introduction to Data Engineering — *Oct 2026* · [`QUQ2GJ45E3L0`](https://www.coursera.org/account/accomplishments/records/QUQ2GJ45E3L0)
- [x] IBM: ETL and Data Pipelines with Shell, Airflow and Kafka — *Oct 2026* · [`DBSJ88E7SPY3`](https://www.coursera.org/account/accomplishments/records/DBSJ88E7SPY3)
- [x] University of Colorado Boulder: Project Management: Foundations and Initiation — *Oct 2026* · [`5PTXWIG88KI3`](https://www.coursera.org/account/accomplishments/records/5PTXWIG88KI3)
- [x] IBM: Introduction to Artificial Intelligence (AI) — *Oct 2026* · [`B09KBMTPOB4Z`](https://www.coursera.org/account/accomplishments/records/B09KBMTPOB4Z)
- [x] Google: Foundations of Business Intelligence — *Oct 2026* · [`CNPGTGA6IAN9`](https://www.coursera.org/account/accomplishments/records/CNPGTGA6IAN9)
- [x] Google: Leadership and Influencing Skills — *Oct 2026* · [`622RSI8G64AZ`](https://www.coursera.org/account/accomplishments/records/622RSI8G64AZ)
- [x] Google: Agile Project Management — *Oct 2026* · [`3LYTNNM2V2BA`](https://www.coursera.org/account/accomplishments/records/3LYTNNM2V2BA)
- [x] MyDIGITAL Corporation: Understanding Digital Transformation — *Oct 2026* · [`J254VOR8S3OE`](https://www.coursera.org/account/accomplishments/records/J254VOR8S3OE)
- [x] Google: Foundations of Project Management — *Oct 2026* · [`CJW2XK3ENZYB`](https://www.coursera.org/account/accomplishments/records/CJW2XK3ENZYB)
- [x] AWS Academy Graduate: Cloud Data Pipeline Builder — *Jul 2026* · [Credly](https://www.credly.com/badges/387e8a78-93d7-46de-aade-e774e56dc5e1/linked_in_profile)
- [x] AWS Academy Graduate: Cloud Developing — *Jul 2026* · [Credly](https://www.credly.com/badges/ba237ce2-be74-4912-bd2c-be33d7eb0ba0/linked_in_profile)
- [x] Alteryx Designer Core Certification — *May 2026 (Expires May 2028)* · [Credly](https://www.credly.com/badges/435de864-37de-4262-92cc-839efd54a15b/linked_in_profile)
- [x] AWS Academy Graduate: Cloud Foundations — *May 2026*
- [x] Microsoft Certified: Azure Data Fundamentals (DP-900) — *Feb 2026* · [Credly](https://www.credly.com/badges/d4cb8f77-edfe-47d9-a92c-1fc2bd4ff433/linked_in_profile)

</details>

<img src="t-telemetry.svg" width="100%" alt="05 telemetry" />

<img src="telemetry.svg" width="100%" alt="telemetry" />

<div align="center">

<a href="https://bellaazharr.github.io/"><img src="footer.svg" width="100%" alt="end of transmission" /></a>

</div>
