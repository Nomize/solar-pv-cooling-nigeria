# ☀️ Solar PV and Cooling Demand for a Building in Nigeria

![Renewables.ninja](https://img.shields.io/badge/data-Renewables.ninja-F5A623) ![Hourly](https://img.shields.io/badge/resolution-8%2C760%20hours-blue) ![Energy](https://img.shields.io/badge/topic-energy%20transition-2ea44f)

> A year of hourly simulation (2025) testing how much of a building's cooling demand a solar array can really meet, and whether **hardware or behaviour** matters more.

**[Full report (PDF)](PV_cooling_simulation_report.pdf)** · **[Figures](figures/)** · **[Portfolio](https://nomize.github.io/Nneoma_Portfolio/)** · *Sustainability – Energy Transition course, M1 AIRE, Université Paris Cité, Nov 2026*

## At a glance

| | |
|---|---|
| **Question** | How much cooling demand can 1 kWp of PV meet in central Nigeria (9.02°N, 8.07°E), and what improves it? |
| **Data** | Renewables.ninja PV model (GSEE) and heating/cooling demand model, MERRA-2 weather, 8,760 hourly values |
| **Methods** | baseline + scenarios (tracking, tilt, thermal mass, comfort threshold, array size), three performance metrics |
| **Headline** | PV meets **31.9%** of demand because of **timing**; a **2 °C** comfort shift cuts demand by **68%** |

## Metrics

| Metric | Formula | Meaning |
|---|---|---|
| Simple ratio | ΣPV / Σdemand | annual energy balance (ignores timing) |
| **PV share** | Σmin(PV, demand) / Σdemand | demand actually met by solar |
| Effective use | Σmin(PV, demand) / ΣPV | solar output actually used |

## Results

**Baseline:** fixed panel, tilt 35°, south-facing, cooling above 20 °C

| Annual PV | Capacity factor | Demand | Simple ratio | PV share | Effective use |
|---:|---:|---:|---:|---:|---:|
| 1,484 kWh/kWp | 16.9% | 3,630 units (all cooling) | 40.9% | **31.9%** | 77.9% |

**Scenarios**

| Change | Result | Verdict |
|---|---|---|
| Single-axis tracking | +16.6% yield, PV share 35.4%, effective use 73% | small gain |
| Tilt 35° → 10° (with tracking) | +1.7% more yield | negligible |
| Building thermal mass | peak 0.88 → 1.00, annual total unchanged | affects sizing, not energy |
| **Cooling threshold 20 → 22 °C** | **−68% demand**, −72% grid demand, effective use 78% → 31% | biggest lever |
| Array 1 → 5 kWp | PV share 35% → 45%, effective use 73% → 18% | diminishing returns |

**Reading:**
- PV peaks around **12:00**; cooling peaks near **17:00** and runs all night, so about 55% of demand happens without sun.
- An "ecological" building (22 °C) needs a **smaller** array (≈0.7 kWp vs 2.1 kWp to match annual demand) or storage. Simply adding panels mostly adds midday surplus.

## Figures

| Average day (local time) | Monthly totals |
|---|---|
| ![](figures/daily_profile.png) | ![](figures/monthly_totals.png) |

## What I learned

- **Energy totals hide timing:** an hourly match is what decides self-consumption.
- **Demand-side behaviour** can outperform hardware upgrades, but it changes what the "right" system size is.

## Limitations

Demand is modelled for a notional building (units treated as kWh), with no storage, grid export or real measurements, so results are illustrative. See section 9 of the report.

## Repository

```
PV_cooling_simulation_report.pdf   full report with methods, tables and discussion
figures/                           daily profile and monthly totals
```
