# How It's Made

For modellers and the curious: how a day's HRDPS forecast becomes the dashboard. To *use* the dashboard, see
[Get Started](get-started.md).


All three tool chains share one weather input: HRDPS, downloaded once and corrected once. They differ in **where**
SNOWPACK is run (hexagon × band, grid cell, station) and in **which data** drives it.

```mermaid
flowchart LR
  A[HRDPS raw<br/>MSC Datamart] --> B[HRDPS downscaled<br/>lapse-rate corrected cells]
  B --> H[Semi-distributed<br/>hexagon x band SMETs]
  B --> G[Fully gridded<br/>one SMET per cell]
  B --> S[Stations<br/>observations + HRDPS]
  O[Station feeds<br/>AvCan, WB, Wiegele] --> S
  H --> M[SNOWPACK<br/>flat + 4 slopes]
  G --> M
  S --> M
  M --> P[Post-processing<br/>indices, PWL, datetags]
  P --> X[Weather extras<br/>new snow, rain, wind, snowline]
  P --> V[AvAPro<br/>avalanche problems]
  X --> D[Dashboard]
  V --> D
```

The same chain with the data at each step: what format it is stored in, which script writes it, and where it lives.

```mermaid
flowchart TB
  subgraph RAW["1 · Raw — GRIB2 / provider files"]
    A["HRDPS raw<br/>MSC Datamart<br/><small>GRIB2 · nwp_fetch.py<br/>S3 raw/hrdps/</small>"]
    O["Station feeds<br/>AvCan, WB, Wiegele<br/><small>JSON / XML / HTML .gz · stations_fetch.py<br/>S3 raw/stations/</small>"]
  end
  subgraph DOWN["2 · Downscaled — NetCDF"]
    B["HRDPS downscaled<br/>lapse-rate corrected cells<br/><small>*_cells.nc · hrdps_correct.py + lapse.py<br/>S3 corrected/hrdps/</small>"]
  end
  subgraph SMET["3 · Forcing — SMET"]
    H["Semi-distributed<br/>hexagon x band SMETs<br/><small>smet_hex_v2.py</small>"]
    G["Fully gridded<br/>one SMET per cell<br/><small>smet_grid.py</small>"]
    S["Stations<br/>observations + HRDPS<br/><small>smet_stations.py</small>"]
  end
  subgraph SNP["4 · SNOWPACK — Zarr"]
    M["SNOWPACK<br/>flat + 4 slopes<br/><small>snowpack.zarr · atoolchain</small>"]
  end
  subgraph XS["5 · xsnow — Zarr"]
    P["Post-processing<br/>indices, PWL, datetags<br/><small>xsnowpack.zarr, simplified.zarr,<br/>datetags.json · atoolchain + xsnow</small>"]
  end
  subgraph AVA["AvAPro — Zarr / JSON"]
    V["Avalanche problems<br/><small>avaprob.zarr, problem_series.json<br/>avapro_step.py</small>"]
  end
  subgraph WEB["6 · Dashboard — GeoJSON / JSON"]
    X["Weather extras<br/>new snow, rain, wind, snowline<br/><small>geojson/*.json · geojson_extras.py</small>"]
    D["Dashboard<br/><small>dcfg/operational.json · dcfg_semi.py<br/>site_publish.py → S3 / CloudFront</small>"]
  end
  A --> B
  B --> H
  B --> G
  B --> S
  O --> S
  H --> M
  G --> M
  S --> M
  M --> P
  P --> X
  P --> V
  X --> D
  V --> D
  style RAW fill:#90a4ae2e,stroke:#90a4ae
  style DOWN fill:#64b5f62e,stroke:#64b5f6
  style SMET fill:#81c7842e,stroke:#81c784
  style SNP fill:#ffb74d2e,stroke:#ffb74d
  style XS fill:#ba68c82e,stroke:#ba68c8
  style AVA fill:#e573732e,stroke:#e57373
  style WEB fill:#f062922e,stroke:#f06292
```

## 1. Daily schedule


A timer on the worker starts the daily run at 10:00 UTC (03:00 MT), with a retry two hours later. It uses that day's
**06Z HRDPS run** and processes hexagons first, then the full grid, then stations, so a problem further down never
holds back the hexagons. Each part is published as soon as it is done: main first, then the Banff, MWHS and Whistler
sites, then dev. All of them get hexagons, grid and stations. The worker switches itself off after the run.

| Step | What happens |
|---|---|
| fetch | Wait for the 06Z HRDPS run on Datamart, clip it to BC/Alberta, archive it |
| correct | Lapse-rate correction of every new run to each cell's real elevation; gust and MSC snow level as side products |
| smet | Assemble the hourly forcing per point (nowcast + 48 h forecast), refuse to run on gaps |
| model | `atoolchain` per domain: SNOWPACK and AWSOME's post-processing |
| extras | Weather values for the dashboard filters |
| avapro | AvAPro: avalanche problems per point and the 7-day timeline |
| dcfg / publish | Dashboard config, upload to main, the one-operation sites and dev |
| warm / state | Check the API and profiles; save the snowpack state for the next day |
| serve | Last, after all three parts: hand the new data to the time series and profile services |

## 2. HRDPS raw


- **Model:** ECCC/MSC **HRDPS**, 2.5 km, 4 runs per day (00/06/12/18Z), hourly leads 0–48.
- **Source:** MSC Datamart. The daily run fetches its own 06Z run. A second job at 09:20 UTC
  (02:20 MT) archives every other complete run once.
- **Clip:** a BC/Alberta box (−132…−110° lon, 48…57° lat), cut on the native rotated grid. Values are not changed.
- **Variables (SNOWPACK forcing):** 2 m air temperature (TA), 2 m relative humidity (RH), 10 m wind speed (VW) and
  direction (DW), incoming shortwave (ISWR) and longwave (ILWR) radiation, precipitation (PSUM, WEonG APCP).
- **Also archived:** 10 m wind gust (GUST) and model terrain height (HGT).
- **Season start:** the archive starts 4 Oct 2026, so the simulations start on that day.

## 3. HRDPS downscaled


Every run is turned into hourly time series for **1664 points**: the HRDPS cells of the four operations. Each point's
elevation comes from the 30 m MRDEM.

1. **Nearest cell:** each point takes the nearest HRDPS grid point.
2. **Units:** K → °C, accumulated precipitation and radiation → hourly values.
3. **Lapse-rate correction:** temperature and humidity are moved from the HRDPS terrain height to the point's real
   elevation (`dz = z_DEM − z_HRDPS`) with monthly lapse rates (November: −0.55 °C per 100 m). The dew point is moved
   with its own monthly rate, so humidity stays physically consistent.

![Lapse-rate correction: HRDPS gives 2 m temperature at its smoothed terrain height; each cell is moved to its real elevation (30 m DEM). Peaks get colder, valleys warmer.](assets/images/lapse_correction.svg)

<p class="fig-caption"><strong>Figure 1.</strong> Lapse-rate correction: HRDPS gives 2 m temperature at its smoothed terrain height; each cell is moved to its real elevation (30 m DEM). Peaks get colder, valleys warmer.</p>

4. **Stitching:** the **nowcast** takes each hour from the newest run that covers it with a short lead (1–6 h). The
   **forecast** is the 06Z run, leads 1–48. A missing run is filled from the next older one. A gap stops the run,
   because missing precipitation would otherwise turn into 0 mm.


![How the hourly forcing is assembled: the past from the first 6 hours of each run, the next 48 h from the 06Z run.](assets/images/nowcast_stitching.svg)

<p class="fig-caption"><strong>Figure 2.</strong> How the hourly forcing is assembled: the past from the first 6 hours of each run, the next 48 h from the 06Z run.</p>

Side products for the dashboard, not used by SNOWPACK:

- **Gust:** HRDPS 10 m gust at each point (no correction).
- **MSC snow level:** the WEonG `HGTSNLVL` field at each point, defined only where precipitation is forecast.

## 4. Regions and points


### 4.1 Semi-distributed (hexagons)

- The operation is covered by **15 km hexagons**.
- A cell belongs to hexagon H and band B if its centre lies inside H and its elevation lies in B. Band limits differ
  per operation (see [Operations](operations.md)).
- One SNOWPACK point per hexagon and band: the hourly **median** of its member cells (circular mean for wind
  direction), at the median member elevation.
- Location id `<hexagon>_<band>`, e.g. `R1_ALP`. Region id = hexagon.

![Rogers Pass zoomed in: 15 km hexagons with their mountain icons, the 2.5 km grid cells underneath, and the Fidelity station marker.](assets/images/map_rogers_hex.jpg)

<p class="fig-caption"><strong>Figure 3.</strong> Rogers Pass zoomed in: 15 km hexagons with their mountain icons, the 2.5 km grid cells underneath, and the Fidelity station marker.</p>


### 4.2 Fully gridded

- One SNOWPACK point per HRDPS cell of the operation whose elevation lies inside the operation's bands. Each point
  uses the cell's own corrected series.
- The band of each cell follows from its elevation. The map draws the cells as polygons, with the operation's
  outline.

### 4.3 Stations

- One point per station, at the station's elevation.
- Per field and hour the first valid value wins: **station observation → HRDPS** (nearest cell, moved to the station
  elevation; precipitation +5 % per 100 m). Radiation comes from HRDPS unless the station measures it.
- Station data is downloaded **every 6 h** (00:40, 06:40, 12:40 and 18:40 UTC) and archived, so short provider
  windows (Wiegele keeps 26 h) are not lost.
- Quality control as in last season's notebooks (e.g. RH < 5 % counts as missing).
- 8 aspects at 38° plus flat.

| Station | Operation | Elevation | From the station | From HRDPS |
|---|---|---|---|---|
| Fidelity | Rogers Pass | 1905 m | TA, RH, wind, precipitation | radiation |
| Bosworth lower | Banff | 2210 m | TA, RH, wind (Bosworth upper) | precipitation, radiation |
| Bow Summit | Banff | 2040 m | TA, RH | wind, precipitation, radiation |
| Lookout | Banff | 2640 m | TA, RH, wind | precipitation, radiation |
| Whistler Rendezvous | Whistler | 1920 m | TA, RH, wind, precipitation | radiation |
| Mt St Anne | MWHS | 1900 m | TA, wind, **shortwave and longwave radiation** | RH (sensor fault), precipitation (gauge does not catch snow) |

## 5. SNOWPACK


- AWSOME's `atoolchain` runs SNOWPACK for each domain with the `nwp` flavour, precipitation-driven (no snow depth
  assimilation).
- **Slopes:** flat plus 38° N/E/S/W from the same weather series (stations: 8 aspects).
- **Resume:** every day continues from yesterday's saved snow state. The last 24 h are recomputed with the
  newest analysis, then the forecast is added.
- **Output:** `snowpack.zarr` (time series, every 3 h) and `xsnowpack.zarr` (full layer profiles).

## 6. Post-processing tools


AWSOME's post-processing runs inside `atoolchain` after SNOWPACK:

| Tool | Code |
|---|---|
| atoolchain (runs everything) | [atoolchain](https://gitlab.com/avalanche-warning/snow-cover/model-chains/atoolchain) |
| Punstable | [punstable](https://gitlab.com/avalanche-warning/snow-cover/postprocessing/instability/punstable) |
| PWL | [pwl](https://gitlab.com/avalanche-warning/snow-cover/postprocessing/instability/pwl) |
| Datetags | [datetags](https://gitlab.com/avalanche-warning/snow-cover/postprocessing/instability/datetags) |
| Pwet | [pwet](https://gitlab.com/avalanche-warning/snow-cover/postprocessing/pwet) |

| Step | Output |
|---|---|
| **indices** | Stability indices per layer: `rc_flat`, `sk38`, `lwc`, `punstable`, `rta`, `sk38_ccl`, `sk38_ccl_rta` |
| **pwl** | Persistent weak layers: SH, DH, FCxr, FC layers; unstable when Punstable ≥ 0.77 (only FCxr/FC go through that threshold) |
| **datetags** | Groups layers by the precipitation event that buried them, per region and band (e.g. "2026-10-24") |
| **simplified** | One summary per location, slope and time step: the most critical layer per index with its depth, grain type, datetag and size estimate |
| **dashboard** | GeoJSON files (every 6 h, whole season, one file per aspect) and the dashboard config |

snowpackbc then adds:

- **Weather extras** (`geojson_extras.py`): new snow 24/48 h, rain 24 h, wind, gust, air temperature, snowline, MSC
  snow level. See [Weather Data](panels.md#weather-data).
- **Avalanche problems** (`avapro_step.py`): **AvAPro v3** reads the full layer profiles (`xsnowpack.zarr`) of every
  hexagon band, grid cell and station and finds storm slab, wind slab, wet snow, persistent and deep persistent
  problems. It continues from the day before, like SNOWPACK. Experimental, not validated. See
  [Avalanche Problem](panels.md#grain-type) and the
  [method](https://machtlp.github.io/AWSOMEBC_Infrastructure/avapro/){target=_blank}.
- **Dashboard config**: semi-distributed display, the aspect / elevation rose ("Location"), weather filters,
  classification by Sk38_CCL by default.

## 7. Dashboard


- A static site (AWSOME's dashboard frontend `albina-admin-gui` with the snowpackbc patches) is served from S3 behind
  CloudFront.
- Time series and profile views come from AWSOME's API and nivix, which run on AWS Lambda. The first request after a
  quiet spell can take about 15 s.
- **Dev** gets new features first; **main** follows once checked.

See [Get Started](get-started.md).
