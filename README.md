# Hudson Bay Railway Connectivity Shock

**Connectivity disruptions · Causal inference · Spatial econometrics · Northern Canada**

This repository is the public-facing research package in development for the research project:

> **Rail Connectivity Disruptions and Socioeconomic Resilience in Remote Canada: Quasi-Experimental Evidence from the Hudson Bay Railway Corridor, 1996–2021**

## Research Question

How did the 2017–2018 Hudson Bay Railway disruption affect population, employment, and socioeconomic resilience in remote communities along the corridor?

## Empirical Setting

The project studies the temporary loss of rail connectivity between Gillam and Churchill following the 2017 washouts and evaluates heterogeneous effects across communities with different levels of exposure to the railway corridor.

## Empirical Design

The analysis combines a harmonized longitudinal Census subdivision panel with GIS-based infrastructure and accessibility measures.

Applied spatial analysis ([Elhorst, 2014](https://doi.org/10.1007/978-3-642-40340-8)) and baseline DiD, with preliminary spatial estimates of direct and spillover effects ([Delgado & Florax, 2015](https://doi.org/10.1016/j.econlet.2015.10.035)) and ongoing network-interference analysis ([Herskovic & Segal, 2026](https://doi.org/10.3386/w35807)). Refining event-study and robustness analyses, treatment-effect heterogeneity, and distinctions between directly affected and indirectly exposed communities.

### Spatial exposure and heterogeneity

The project examines treatment-effect heterogeneity by transportation access, remoteness, and network exposure. Spatial exposure and spillover measures are being developed to distinguish directly affected communities from indirectly exposed controls. The spatial DiD framework of [Delgado & Florax (2015)](https://doi.org/10.1016/j.econlet.2015.10.035) provides a reference for direct and indirect treatment effects; preliminary implementation is complete, while specification checks and inference remain work in progress. Ongoing work draws on [Herskovic & Segal (2026)](https://doi.org/10.3386/w35807) to investigate network interference and threats to identification.

**Core methods:** `Spatial Analysis` · `Difference-in-Differences` · `Event Studies` · `Fixed Effects` · `Spatial Exposure`

**Complementary diagnostics and robustness methods:** `Moran's I` · `LISA` · `Synthetic Control`

## Public methods demonstration

- [Synthetic-data TWFE and spatial DiD notebook](notebooks/00_synthetic_spatial_did_demo.ipynb) — runnable example comparing the baseline and spatial extension with explicit FWL residualization and municipality-clustered covariance. All simulated data and estimates are illustrative, not the actual Churchill study results. Install `numpy`, `pandas`, `scipy`, and `ipython` to run the notebook.

The remaining numbered scripts in `code/` are scaffolding. The empirical research notebooks and underlying data are not yet included in the public package.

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
