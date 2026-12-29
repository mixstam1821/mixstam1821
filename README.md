<p align="center">
  <img src="assets/banner-data-engineer.svg" width="100%" alt="Michael Stamatis, data engineer with a PhD in atmospheric physics. I build reliable pipelines and fast data tools."/>
</p>

<p align="center">
  <a href="https://mixstam.netlify.app/"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/michael-stamatis-85756116a/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="https://www.researchgate.net/profile/Michael-Stamatis-2"><b>ResearchGate</b></a> &nbsp;·&nbsp;
  <a href="mailto:mixstam1453@gmail.com"><b>Email</b></a>
</p>

**I turn large volumes of sensor and satellite data into tables and tools people can rely on.**

- **In production:** AWS and PySpark pipelines for **BMW and Audi**, millions of sensor records daily. Cut a core daily job from **8 hours to 5**
- **In research:** 20+ TB of satellite and climate data, a PhD and four first-authored papers
- **In open source:** a data pipeline designed to recover by itself, and a Rust engine that renders a full-disk satellite image in about 0.3 seconds

## Experience

**Data Engineer, NIKI Digital Engineering** · Jun 2024 – present · remote
- Cut a daily processing job from **8 hours to 5**. It flattens raw, nested JSON-like data into hundreds of tables
- Reduced the run time of several post-processing jobs by about **30%**
- Build production ETL for BMW and Audi vehicle data with AWS Glue, PySpark, S3 and Athena
- Design the tables and schemas behind production analytics, together with stakeholders
- Develop SQL transformations and data-quality checks for time-series sensor data
- Automate ECU and hardware-in-the-loop testing with Python and EXAM

**PhD Researcher, Atmospheric Physics, University of Ioannina** · Oct 2020 – Sep 2025
- Built CLARISC, a cloud database that integrates EUMETSAT and NASA datasets
- Engineered pipelines for 20+ TB of multi-dimensional data with Python, xarray, Dask and SQL

## Selected projects

### 🛰️ [mtgflow](https://github.com/mixstam1821/mtgflow): a 10-minute pipeline designed to recover by itself

Turns new Meteosat images into SQL tables of cold storm clouds per region, every 10 minutes.

| When this happens | The pipeline does this |
|---|---|
| Data arrives late or a run is missed | Compares what exists with what should exist, and fills the gap |
| A task runs twice | Nothing changes, because every write is idempotent |
| The database is lost | Rebuilds the raw tables from Parquet |
| The main DAG hangs silently | A separate monitoring DAG notices the stale data |

One command starts the whole platform on synthetic demo data, and CI starts that same stack.
`Airflow` `dbt` `Postgres` `S3` `Grafana` `Docker` · [Design decisions and their price](https://github.com/mixstam1821/mtgflow#design-decisions)

### 🔥 [heatlake](https://github.com/mixstam1821/heatlake): one lakehouse codebase, for a laptop or AWS

<a href="https://github.com/mixstam1821/heatlake"><img src="https://raw.githubusercontent.com/mixstam1821/heatlake/main/docs/heatlake1.png" width="50%" align="right" alt="heatlake dashboard: Mediterranean summers now bring 32 heatwave days, up from 7"/></a>

**Result:** Mediterranean stations now average **32 heatwave days per summer, up from 7** in 1961–1990.

- 60+ years of NOAA station records from 21 countries
- Local Spark and DuckDB, or Glue and Athena with Terraform
- Moving-window percentiles with a single shuffle
- Safe re-runs, incremental loads and 17 dbt tests

`PySpark` `dbt` `Airflow` `AWS Glue` `Athena` `Terraform`

[Interactive report](https://mixstam1821.github.io/heatlake/) · [Where to look in the code](https://github.com/mixstam1821/heatlake#where-to-look-in-the-code)

<br clear="both"/>

### 🧊 [fcicube](https://github.com/mixstam1821/fcicube): ten days of satellite images in one dataset, not 1,440 zip files

Writes cloud-ready Zarr v3 to S3, GCS or disk, with crash-safe commits, backfills in any order and a repair command. For Europe it downloads only about 9 of the 40 files in each delivery.
`Python` `S3` `Zarr` `Docker` `Kubernetes CronJob` · `pip install "fcicube[all]"`

### ⚡ [fcirgb](https://github.com/mixstam1821/fcirgb): a full-disk satellite image in about 0.3 seconds

A Rust engine with a Python API. **80–115× faster** than satpy's nearest-neighbour resampler, with 4–7× less memory. The [benchmark](https://github.com/mixstam1821/fcirgb#benchmarks) lists the hardware, the method and every engine tested.
`Rust` `Python` `HDF5`

### Also

- [**fcibolt**](https://github.com/mixstam1821/fcibolt): next-hour lightning forecasts with PyTorch. Average precision 0.578, against 0.490 for LightGBM
- [**fastsl2p**](https://github.com/mixstam1821/fastsl2p): Sentinel-2 vegetation maps in Rust. A full tile in about a minute and 1.25 GB of memory
- [**charmi**](https://github.com/mixstam1821/charmi): interactive charts and one-file dashboards in Python. `pip install charmi`

## Tools

| | |
|---|---|
| **Used in production** | Python, SQL, PySpark, AWS Glue, Athena, S3, Parquet |
| **Used in my open-source projects** | Airflow, dbt, Docker, Terraform, GitHub Actions, Postgres, DuckDB, Grafana, Zarr, Rust, PyTorch |
| **Used in research** | xarray, Dask, NetCDF, EUMETSAT and NASA data |

## Peer-reviewed papers, all as first author

1. **Which are the main drivers of global dimming and brightening?** *Atmospheric Research*, 2025. [doi](https://doi.org/10.1016/j.atmosres.2025.108140)
2. **How strong are the links between global warming and surface solar radiation changes?** *Climatic Change*, 2024. [doi](https://doi.org/10.1007/s10584-024-03810-6)
3. **An assessment of global dimming and brightening during 1984–2018 using the FORTH radiative transfer model and ISCCP satellite and MERRA-2 reanalysis data.** *Atmosphere*, 2023. [doi](https://doi.org/10.3390/atmos14081258)
4. **Interdecadal changes of the MERRA-2 incoming surface solar radiation (SSR) and evaluation against GEBA & BSRN stations.** *Applied Sciences*, 2022. [doi](https://doi.org/10.3390/app121910176)
