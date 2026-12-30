<p align="center">
  <img src="assets/banner-data-engineer.svg" width="100%" alt="Michael Stamatis, data engineer with a PhD in atmospheric physics. I build reliable pipelines and fast data tools."/>
</p>

<p align="center">
  <a href="https://mixstam.netlify.app/"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/michael-stamatis-85756116a/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="https://www.researchgate.net/profile/Michael-Stamatis-2"><b>ResearchGate</b></a> &nbsp;·&nbsp;
  <a href="mailto:mixstam1453@gmail.com"><b>Email</b></a>
</p>

**I build data pipelines for BMW and Audi vehicle data, and open-source tools that make satellite data fast and easy to use.**

- **In production:** AWS and PySpark pipelines over millions of sensor records a day. Cut a core daily job from **8 hours to 5**
- **In open source:** Airflow and dbt pipelines, Rust engines, forecasts verified on real data, and **4 packages on PyPI**
- **In research:** a PhD on 20+ TB of satellite and climate data, with four first-author papers

Open to **data engineering** and **scientific software** roles · [mixstam1453@gmail.com](mailto:mixstam1453@gmail.com)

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

## Open-source projects

### 🔧 Data engineering

| Project | What it does | Built with |
|:---|:---|:---|
| [**mtgflow**](https://github.com/mixstam1821/mtgflow) | Scheduled pipeline from real Meteosat images to tested SQL tables. Finds and fills its own gaps | Airflow, dbt, Postgres, S3, Grafana, Docker |
| [**heatlake**](https://github.com/mixstam1821/heatlake) | 60+ years of weather station records turned into heatwave statistics. Same code on a laptop or on AWS | PySpark, dbt, Airflow, Glue, Athena, Terraform |
| [**fcicube**](https://github.com/mixstam1821/fcicube) | Turns about 40 satellite files every 10 minutes into one cloud datacube, with crash-safe writes and backfills. `pip install fcicube` | Python, Zarr, S3, Docker, Kubernetes |

### ⚡ High-performance scientific software

| Project | What it does | Built with |
|:---|:---|:---|
| [**aktina**](https://github.com/mixstam1821/aktina) | Radiative transfer model for solar (shortwave) and thermal (longwave) radiation, at the ground and at the top of the atmosphere. Built on ECMWF's ecRad and RTE+RRTMGP. [Checked against ground stations](https://mixstam1821.github.io/aktina/validation/) in 17 places | Rust, Python (PyO3), NetCDF |
| [**fcirgb**](https://github.com/mixstam1821/fcirgb) | Full-disk satellite image in about 0.3 s on a laptop, [80–115× faster](https://github.com/mixstam1821/fcirgb#benchmarks) than satpy's nearest-neighbour resampler. `pip install fcirgb` | Rust, Python (PyO3), HDF5 |
| [**fastsl2p**](https://github.com/mixstam1821/fastsl2p) | Vegetation maps from Sentinel-2: a full tile in about a minute with 1.25 GB of memory. `pip install fastsl2p` | Rust, Python (PyO3), GeoTIFF |

### 🧠 Machine learning and AI

| Project | What it does | Built with |
|:---|:---|:---|
| [**fcisun**](https://github.com/mixstam1821/fcisun) | Solar radiation for the next 3 hours, with uncertainty bands, a live map and PV power. Error 14–25% smaller than cloud motion on 8 unseen test days | PyTorch, LightGBM, Zarr, Docker |
| [**fcibolt**](https://github.com/mixstam1821/fcibolt) | Next-hour lightning forecasts, tested on days the model never saw. Average precision 0.578, against 0.490 for LightGBM | PyTorch, LightGBM, Zarr, Docker |
| [**limblight**](https://github.com/mixstam1821/limblight) | 5,288 exoplanets, from raw catalogue to tested tables, and a neural network that reads their JWST spectra [in your browser](https://mixstam1821.github.io/limblight/) | DuckDB, dbt, Dagster, PyTorch |
| [**Tethys**](https://github.com/mixstam1821/Tethys) | Answers climate questions about Greece in plain language, from ERA5 data | LLM tool calling, MCP, FastAPI |

### 🛠️ Developer tools and data apps

| Project | What it does | Built with |
|:---|:---|:---|
| [**piotr**](https://github.com/mixstam1821/piotr) | Lightweight code editor with terminal, Git, SSH editing and crash recovery. Linux, Windows and macOS | Rust, egui |
| [**charmi**](https://github.com/mixstam1821/charmi) | Interactive charts, one-file dashboards and live apps from a DataFrame. `pip install charmi` | Python, ECharts, FastAPI |
| [**Xenia**](https://github.com/mixstam1821/Xenia) | Satellite and climate files on an interactive 3D globe. [Live demo](https://huggingface.co/spaces/mixstam1453/Xenia) | FastAPI, MapLibre, satpy |

## Two pipelines in detail

### 🛰️ [mtgflow](https://github.com/mixstam1821/mtgflow): a 10-minute pipeline designed to recover by itself

Turns new Meteosat images into SQL tables of cold storm clouds per region, every 10 minutes.

| When this happens | The pipeline does this |
|---|---|
| Data arrives late or a run is missed | Compares what exists with what should exist, and fills the gap |
| A task runs twice | Nothing changes, because every write is idempotent |
| The database is lost | Rebuilds the raw tables from Parquet |
| The main DAG hangs silently | A separate monitoring DAG notices the stale data |

Tested on real data over Greece. A demo on synthetic data starts with one command, and CI starts that same stack.
`Airflow` `dbt` `Postgres` `S3` `Grafana` `Docker` · [Design decisions and their price](https://github.com/mixstam1821/mtgflow#design-decisions)

### 🔥 [heatlake](https://github.com/mixstam1821/heatlake): one lakehouse codebase, for a laptop or AWS

<a href="https://github.com/mixstam1821/heatlake"><img src="https://raw.githubusercontent.com/mixstam1821/heatlake/main/docs/heatlake1.png" width="50%" align="right" alt="heatlake dashboard: Mediterranean summers now bring 32 heatwave days, up from 7"/></a>

**Result:** Mediterranean stations now average **32 heatwave days per summer, up from 7** in 1961–1990.

- 60+ years of NOAA records: 21 countries scanned, 125 stations in 8 countries with long enough data to compare
- Local Spark and DuckDB, or Glue and Athena with Terraform
- Moving-window percentiles with a single shuffle
- Safe re-runs, incremental loads and 17 dbt tests

`PySpark` `dbt` `Airflow` `AWS Glue` `Athena` `Terraform`

[Interactive report](https://mixstam1821.github.io/heatlake/) · [Where to look in the code](https://github.com/mixstam1821/heatlake#where-to-look-in-the-code)

<br clear="both"/>

## Tools

**Bold** = used in production at work. The rest comes from my open-source projects and research.

| | |
|:---|:---|
| **Languages** | **Python**, **SQL**, **Bash**, Rust, Fortran |
| **Data processing** | **PySpark**, **Pandas**, DuckDB, Dask, xarray |
| **Orchestration and modelling** | Airflow, Dagster, dbt |
| **Cloud and storage** | **AWS Glue**, **Athena**, **S3**, **Parquet**, Postgres, Zarr, NetCDF |
| **DevOps** | **Git**, **Linux**, Docker, Terraform, GitHub Actions, Grafana |
| **Testing** | **pytest**, **dbt tests** |
| **Machine learning** | PyTorch, LightGBM, scikit-learn |
| **Full-stack development** | Backend: FastAPI, Flask · Frontend: JavaScript, HTML, CSS, ECharts, MapLibre |

## Peer-reviewed papers, all as first author

1. **Which are the main drivers of global dimming and brightening?** *Atmospheric Research*, 2025. [doi](https://doi.org/10.1016/j.atmosres.2025.108140)
2. **How strong are the links between global warming and surface solar radiation changes?** *Climatic Change*, 2024. [doi](https://doi.org/10.1007/s10584-024-03810-6)
3. **An assessment of global dimming and brightening during 1984–2018 using the FORTH radiative transfer model and ISCCP satellite and MERRA-2 reanalysis data.** *Atmosphere*, 2023. [doi](https://doi.org/10.3390/atmos14081258)
4. **Interdecadal changes of the MERRA-2 incoming surface solar radiation (SSR) and evaluation against GEBA & BSRN stations.** *Applied Sciences*, 2022. [doi](https://doi.org/10.3390/app121910176)
