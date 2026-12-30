# Hudson Bay Railway Connectivity Shock

**Connectivity disruptions · Causal inference · Spatial econometrics · Northern Canada**

This repository contains the reproducible workflow for the research project:

> **Rail Connectivity Disruptions and Demographic Resilience in Remote Canada: Quasi-Experimental Evidence from the Hudson Bay Railway Corridor, 1996–2021**

## Research Question

How did the 2017–2018 Hudson Bay Railway disruption affect population, employment, and socioeconomic resilience in remote communities along the corridor?

## Empirical Setting

The project studies the temporary loss of rail connectivity between Gillam and Churchill following the 2017 washouts and evaluates heterogeneous effects across communities with different levels of exposure to the railway corridor.

## Empirical Design

The analysis combines a harmonized longitudinal Census subdivision panel with GIS-based infrastructure and accessibility measures.

Applied spatial analysis ([Elhorst, 2014](https://doi.org/10.1007/978-3-642-40340-8)) and quasi-experimental DiD and event-study methods ([Ashenfelter & Card, 1985](https://davidcard.berkeley.edu/papers/train-prog-estimates.pdf); [Delgado & Florax, 2015](https://doi.org/10.1016/j.econlet.2015.10.035)), testing robustness to alternative comparison groups.

### Spatial exposure and heterogeneity

The project examines treatment-effect heterogeneity by transportation access, remoteness, and network exposure. Spatial exposure and spillover measures are being developed to distinguish directly affected communities from indirectly exposed controls. The spatial DiD framework of Delgado and Florax provides a reference for direct and indirect treatment effects; implementation and robustness assessment remain work in progress.

**Core methods:** `Spatial Analysis` · `Difference-in-Differences` · `Event Studies` · `Fixed Effects` · `Spatial Exposure`

**Complementary diagnostics and robustness methods:** `Moran's I` · `LISA` · `Synthetic Control`

## Repository Structure

- `notebooks/` — analysis and robustness notebooks
- `src/` — reusable data-processing and estimation code
- `data/` — data documentation and source notes
- `figures/` — maps, event-study figures, and diagnostics

## Status

**Work in progress.** Results are preliminary and the empirical design is still being refined. Public source data will be documented here; restricted or non-redistributable material will not be committed.

## Author

**Fabrizzio Rodriguez**  
MA Economics, University of Manitoba
