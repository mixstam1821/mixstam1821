<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Dr. Michael Stamatis, data engineer with a PhD in atmospheric physics. I build fast, open tools that turn raw satellite data into answers."/>
</p>

<p align="center">
  <a href="https://mixstam.netlify.app/"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/michael-stamatis-85756116a/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="https://www.researchgate.net/profile/Michael-Stamatis-2"><b>ResearchGate</b></a> &nbsp;·&nbsp;
  <a href="mailto:mixstam1453@gmail.com"><b>Email</b></a>
</p>

By day I build **AWS and PySpark pipelines for BMW and Audi** at NIKI Digital Engineering, processing millions of sensor records daily. In the open, I write **Rust engines, machine-learning models and data platforms for Earth observation**.

<table>
  <tr>
    <td align="center" valign="top" width="25%"><h3>85–115×</h3>faster than satpy's nearest resampler (<a href="https://github.com/mixstam1821/fcirgb#benchmarks">benchmark</a>)</td>
    <td align="center" valign="top" width="25%"><h3>4 packages</h3>on PyPI, two of them with Rust engines</td>
    <td align="center" valign="top" width="25%"><h3>20+ TB</h3>of satellite and climate data processed in my PhD</td>
    <td align="center" valign="top" width="25%"><h3>4 papers</h3>first-authored and peer-reviewed</td>
  </tr>
</table>

## An open stack for Europe's newest weather satellite

Meteosat Third Generation scans the full disk every 10 minutes and delivers each scan as about 40 compressed files. I built the path from those files to a lightning forecast.

```mermaid
flowchart LR
  E["EUMETSAT<br/>MTG imager + lightning"] --> C["<b>fcicube</b><br/>Zarr datacubes"]
  E --> R["<b>fcirgb</b><br/>Rust rendering"]
  C --> B["<b>fcibolt</b><br/>lightning in the next hour"]
  E --> B
  C --> M["<b>mtgflow</b><br/>scheduled SQL tables"]
  R --> X["<b>Xenia</b><br/>3D globe viewer"]
```

### ⚡ [fcibolt](https://github.com/mixstam1821/fcibolt): where will lightning strike in the next hour?

<a href="https://github.com/mixstam1821/fcibolt"><img src="https://raw.githubusercontent.com/mixstam1821/fcibolt/main/assets/Screenshot_20261223_025253.png" width="100%" alt="fcibolt live lightning probability map over Greece, next to observed lightning strikes"/></a>

<sub>Left: fcibolt's live forecast. Right: strikes observed by Blitzortung.org.</sub>

A U-Net that gives a calibrated lightning probability for every 2 km pixel, day and night, without radar. It is trained on the satellite's own Lightning Imager and runs live over Greece.

| Test on 1,063 full scenes | U-Net | LightGBM | Persistence |
|---|---:|---:|---:|
| Average precision | **0.578** | 0.490 | 0.311 |
| Brier skill score | **0.397** | 0.329 | 0.244 |
| Critical success index | **0.388** | 0.333 | 0.289 |

The split is by whole days, with 95% confidence intervals and [published limitations](https://github.com/mixstam1821/fcibolt#results-on-real-mtg-data).
`PyTorch` `LightGBM` `Zarr` `Docker`

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🦀 <a href="https://github.com/mixstam1821/fcirgb">fcirgb</a></h3>
      <p><b>A full-disk RGB composite in about 0.3 s</b>, where satpy's nearest resampler takes 25 s, with 4–7× less memory. One Rust binary and a Python package.</p>
      <p><code>pip install fcirgb</code></p>
      <p><a href="https://pypi.org/project/fcirgb/"><img src="https://img.shields.io/pypi/v/fcirgb?label=PyPI&color=3f7f86" alt="fcirgb version on PyPI"/></a></p>
    </td>
    <td width="50%" valign="top">
      <h3>🧊 <a href="https://github.com/mixstam1821/fcicube">fcicube</a></h3>
      <p><b>Thousands of raw files become one lazy array.</b> Sharded Zarr v3 on S3, GCS or disk, with crash-safe commits and idempotent ingest. For Europe it downloads about 9 of 40 files per scan.</p>
      <p><code>pip install fcicube</code></p>
      <p><a href="https://pypi.org/project/fcicube/"><img src="https://img.shields.io/pypi/v/fcicube?label=PyPI&color=3f7f86" alt="fcicube version on PyPI"/></a></p>
    </td>
  </tr>
</table>

## Rust and science beyond weather

### 🌱 [fastsl2p](https://github.com/mixstam1821/fastsl2p): vegetation maps from Sentinel-2

<a href="https://github.com/mixstam1821/fastsl2p"><img src="https://raw.githubusercontent.com/mixstam1821/fastsl2p/main/assets/Screenshot_20261219_124025.png" width="100%" alt="Six vegetation variables mapped from Sentinel-2 with fastsl2p"/></a>

**A whole 110 × 110 km tile, all six variables, in about a minute on 2 cores and 1.25 GB of memory.** The reference SL2P-PYTHON needs about 12 GB per variable, and the results match it to floating-point rounding. It can also stream just your field from the cloud, with no download.
`Rust` `PyO3` `pip install fastsl2p` · [Showcase](https://mixstam1821.github.io/fastsl2p/assets/fastsl2p_showcase.html)

### 🔭 [Tandem](https://github.com/mixstam1821/Tandem): hidden companions of stars in Gaia DR4

A blind orbit search that uses a star's position and its velocity at the same time. Across 19,936 stars it found **770 orbits supported by both records, 70 of them absent from the Gaia orbit tables I checked** (candidates, not yet confirmed; about 6 of the 770 are expected to be false). It also recovers the black hole Gaia BH3 blind from the raw epochs.
`Rust` `scikit-learn` · [Live report](https://mixstam1821.github.io/Tandem/)

## Data engineering, end to end

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🔥 <a href="https://github.com/mixstam1821/heatlake">heatlake</a></h3>
      <p><b>Mediterranean summers now bring 32 heatwave days, up from 7.</b> Station averages, 2017–2026 against 1961–1990. The pipeline rebuilds that answer from NOAA station records, on a laptop or on AWS with the same code.</p>
      <p><code>PySpark</code> <code>dbt</code> <code>Airflow</code> <code>Glue</code> <code>Athena</code> <code>Terraform</code></p>
      <p><a href="https://mixstam1821.github.io/heatlake/">Interactive report</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>🛰️ <a href="https://github.com/mixstam1821/mtgflow">mtgflow</a></h3>
      <p><b>New satellite images become SQL tables every 10 minutes.</b> It fills its own gaps, tolerates late data and re-runs, and can rebuild its raw tables from Parquet. One command starts the whole platform on synthetic demo data.</p>
      <p><code>Airflow</code> <code>dbt</code> <code>Postgres</code> <code>S3</code> <code>Grafana</code> <code>Docker</code></p>
      <p><a href="https://github.com/mixstam1821/mtgflow#what-happens-when-something-goes-wrong">How it handles failure</a></p>
    </td>
  </tr>
</table>

## Tools I made because I wanted them

| | |
|---|---|
| [**Xenia**](https://github.com/mixstam1821/Xenia) | MTG products and climate NetCDF files on an interactive 3D globe. FastAPI, satpy |
| [**charmi**](https://github.com/mixstam1821/charmi) | Interactive ECharts from Python: one line for a chart, one file for a dashboard. `pip install charmi` · [Showcase](https://mixstam1821.github.io/charmi/showcase.html) |
| [**piotr**](https://github.com/mixstam1821/piotr) | A lightweight native code editor in Rust, with terminal, Git, SSH and split views |
| [**Aether**](https://github.com/mixstam1821/Aether) | Fast NetCDF explorer: click a pixel, get its time series, anomalies and trend |
| [**EarthSense**](https://github.com/mixstam1821/EarthSense) | My PhD thesis as an interactive web app · [Live](https://mixstam1453-earthsense.hf.space/landing) |

## Experience

**Data Engineer & Test Automation Developer, NIKI Digital Engineering** · Jun 2024 – present · remote
- Production ETL for BMW and Audi vehicle data with AWS Glue, PySpark, S3 and Athena
- SQL transformations, schema design and data-quality validation for time-series sensor data
- Automated ECU validation and hardware-in-the-loop testing with Python and EXAM

**PhD Researcher, Atmospheric Physics, University of Ioannina** · Oct 2020 – Sep 2025
- Built CLARISC, a cloud database that integrates EUMETSAT and NASA satellite datasets
- Pipelines for ERA5, CERES and MERRA-2 with xarray, Dask and Fortran on HPC

## Research

My thesis asked why the sunlight reaching the Earth's surface has changed since the 1980s ("global dimming and brightening").

1. **Which are the main drivers of global dimming and brightening?** *Atmospheric Research*, 2025. [doi](https://doi.org/10.1016/j.atmosres.2025.108140)
2. **How strong are the links between global warming and surface solar radiation changes?** *Climatic Change*, 2024. [doi](https://doi.org/10.1007/s10584-024-03810-6)
3. **An assessment of global dimming and brightening during 1984–2018 using the FORTH radiative transfer model and ISCCP satellite and MERRA-2 reanalysis data.** *Atmosphere*, 2023. [doi](https://doi.org/10.3390/atmos14081258)
4. **Interdecadal changes of the MERRA-2 incoming surface solar radiation (SSR) and evaluation against GEBA & BSRN stations.** *Applied Sciences*, 2022. [doi](https://doi.org/10.3390/app121910176)

## Stack

**Languages** Python, SQL, Rust, Java, JavaScript, Fortran<br/>
**Data** PySpark, dbt, Airflow, Dask, xarray, Zarr, Parquet, Postgres, DuckDB<br/>
**Cloud and ops** AWS (Glue, Athena, S3), Docker, Terraform, GitHub Actions, Linux<br/>
**Machine learning** PyTorch, LightGBM, scikit-learn
