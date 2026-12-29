<p align="center">
  <img src="assets/banner-data-engineer.svg" width="100%" alt="Michael Stamatis, data engineer with a PhD in atmospheric physics. I build reliable pipelines and fast data tools."/>
</p>

<p align="center">
  <a href="https://mixstam.netlify.app/"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/michael-stamatis-85756116a/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="https://www.researchgate.net/profile/Michael-Stamatis-2"><b>ResearchGate</b></a> &nbsp;·&nbsp;
  <a href="mailto:mixstam1453@gmail.com"><b>Email</b></a>
</p>

I'm a data engineer working with **Python, SQL, PySpark and AWS**. At NIKI Digital Engineering I build production pipelines for **BMW and Audi** that process millions of sensor records daily. During my PhD I processed 20+ TB of satellite and climate data.

| | |
|---|---|
| **Processing** | PySpark, Spark SQL, pandas, Dask |
| **Cloud** | AWS Glue, Athena, S3 |
| **Orchestration and modelling** | Airflow, dbt |
| **Storage** | Parquet, Postgres, DuckDB, Zarr |
| **Delivery** | Docker, Terraform, GitHub Actions, pytest, Grafana |
| **Languages** | Python, SQL, Rust, Java |

## Experience

**Data Engineer & Test Automation Developer, NIKI Digital Engineering** · Jun 2024 – present · remote
- Build production ETL for BMW and Audi vehicle data with AWS Glue, PySpark, S3 and Athena
- Design the tables and schemas behind production analytics, together with stakeholders
- Develop SQL transformations and data-quality validation for time-series sensor data
- Automate ECU validation and hardware-in-the-loop testing with Python and EXAM

**PhD Researcher, University of Ioannina** · Oct 2020 – Sep 2025
- Built CLARISC, a cloud database that integrates EUMETSAT and NASA datasets
- Engineered pipelines for 20+ TB of multi-dimensional data with Python, xarray, Dask and SQL

## Data platforms

### 🔥 [heatlake](https://github.com/mixstam1821/heatlake): a lakehouse that runs on a laptop or on AWS

<a href="https://github.com/mixstam1821/heatlake"><img src="https://raw.githubusercontent.com/mixstam1821/heatlake/main/docs/heatlake1.png" width="55%" align="right" alt="heatlake dashboard: Mediterranean summers now bring 32 heatwave days, up from 7"/></a>

Turns 60+ years of public NOAA weather records into a dashboard, refreshed weekly by Airflow.

- **One codebase, two targets:** local Spark and DuckDB, or Glue and Athena, with Terraform for the AWS side
- **PySpark:** moving-window percentiles with a single shuffle, gaps-and-islands with window functions
- **Safe re-runs:** dynamic partition overwrite and incremental yearly loads
- **dbt:** SQL models with 17 tests that check the results, not only nulls

**The answer it gives:** Mediterranean stations now average 32 heatwave days per summer, up from 7 in 1961–1990.

`PySpark` `dbt` `Airflow` `AWS Glue` `Athena` `Terraform` `Docker`

[Interactive report](https://mixstam1821.github.io/heatlake/) · [Where to look in the code](https://github.com/mixstam1821/heatlake#where-to-look-in-the-code)

<br clear="both"/>

### 🛰️ [mtgflow](https://github.com/mixstam1821/mtgflow): a 10-minute pipeline designed to recover by itself

```mermaid
flowchart LR
  S["Satellite images<br/>every 10 min"] --> Z["Datacube<br/>S3"]
  Z --> L["Parquet<br/>S3"]
  Z --> R["Postgres<br/>raw"]
  L -. restore .-> R
  R -->|dbt| M["Postgres<br/>marts"]
  M --> G["Grafana"]
```

| When this happens | The pipeline does this |
|---|---|
| Data arrives late or a run is missed | Compares what exists with what should exist, and fills the gap |
| A task runs twice | Nothing changes, because every write is idempotent |
| The database is lost | Rebuilds the raw tables from Parquet |
| The main DAG hangs silently | A separate monitoring DAG notices the stale data |

One command starts the whole platform on synthetic demo data.
`Airflow` `dbt` `Postgres` `S3` `Grafana` `Docker` · [Design decisions and their price](https://github.com/mixstam1821/mtgflow#design-decisions)

### 🧊 [fcicube](https://github.com/mixstam1821/fcicube): thousands of raw files, one cloud dataset

An ingestion engine that writes sharded Zarr v3 to S3, GCS or disk. It has crash-safe commits, a single-writer lease, order-free backfills and a repair command. For Europe it downloads only about 9 of the 40 files in each delivery.
`Python` `S3` `Zarr` `Docker` `Kubernetes CronJob` `pip install fcicube`

## Performance and machine learning

| | |
|---|---|
| [**fcirgb**](https://github.com/mixstam1821/fcirgb) | Rust image engine with a Python API. **85–115× faster** than satpy's nearest resampler, with 4–7× less memory ([benchmark](https://github.com/mixstam1821/fcirgb#benchmarks)) |
| [**fastsl2p**](https://github.com/mixstam1821/fastsl2p) | Sentinel-2 vegetation maps in Rust. A full tile in about a minute and 1.25 GB, where the reference needs about 12 GB per variable |
| [**fcibolt**](https://github.com/mixstam1821/fcibolt) | Next-hour lightning forecasts with PyTorch, from data download to live map. Average precision 0.578, against 0.490 for LightGBM |
| [**charmi**](https://github.com/mixstam1821/charmi) | Python library for interactive charts, one-file dashboards and live apps. `pip install charmi` |

More: [Tandem](https://github.com/mixstam1821/Tandem) (orbit search in Gaia DR4), [Xenia](https://github.com/mixstam1821/Xenia) (3D satellite viewer), [piotr](https://github.com/mixstam1821/piotr) (code editor in Rust), [EarthSense](https://github.com/mixstam1821/EarthSense) (my PhD as a web app)

<details>
<summary><b>Four first-authored, peer-reviewed papers</b></summary>
<br/>

1. **Which are the main drivers of global dimming and brightening?** *Atmospheric Research*, 2025. [doi](https://doi.org/10.1016/j.atmosres.2025.108140)
2. **How strong are the links between global warming and surface solar radiation changes?** *Climatic Change*, 2024. [doi](https://doi.org/10.1007/s10584-024-03810-6)
3. **An assessment of global dimming and brightening during 1984–2018 using the FORTH radiative transfer model and ISCCP satellite and MERRA-2 reanalysis data.** *Atmosphere*, 2023. [doi](https://doi.org/10.3390/atmos14081258)
4. **Interdecadal changes of the MERRA-2 incoming surface solar radiation (SSR) and evaluation against GEBA & BSRN stations.** *Applied Sciences*, 2022. [doi](https://doi.org/10.3390/app121910176)

</details>
