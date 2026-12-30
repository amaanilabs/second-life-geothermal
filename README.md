# Second Life: Optimizing Geothermal Energy Recovery from Abandoned Petroleum Wells

**Author:** Amaani | AmaaniLabs  
**Current version:** 1.1  
**Research status:** Independent computational engineering research in development

## Project Overview

Second Life investigates the potential of repurposing abandoned petroleum wells for closed-loop geothermal energy recovery.

Using Python-based thermal and hydraulic modelling, the project examines how geological conditions and operational parameters influence geothermal energy recovery and system performance.

## Research Question

How do well depth, geothermal gradient, and circulation flow rate affect net heat-equivalent power in a closed-loop geothermal energy recovery system?

## Research Objectives

- Investigate the relationship between well depth and thermal energy recovery.
- Evaluate the influence of geothermal gradients on system performance.
- Quantify the trade-off between heat extraction and pumping power.
- Identify optimal tested circulation flow rates under different geological conditions.
- Explore the potential of repurposing existing petroleum infrastructure for sustainable energy production.

## Computational Investigation

The investigation comprises 2,431 combined parameter simulations developed using Python and Google Colab.

| Parameter | Minimum | Maximum | Increment |
|---|---:|---:|---:|
| Well depth (m) | 1,000 | 4,000 | 250 |
| Geothermal gradient (K/km) | 20 | 40 | 2 |
| Mass flow rate (kg/s) | 1.00 | 5.00 | 0.25 |

Total configurations: 13 × 11 × 17 = 2,431.

## Computational Methodology

- Geothermal temperature profiling
- Conductive thermal resistance modelling
- Convective heat transfer modelling
- Reynolds, Prandtl, and Nusselt number calculations
- Forward Euler numerical integration
- Darcy–Weisbach pressure loss calculations
- Pumping power estimation
- Thermal-hydraulic trade-off analysis
- Multi-parameter optimization

## Key Research Findings

The highest net heat-equivalent power within the tested parameter space was obtained under the following conditions:

| Parameter | Result |
|---|---:|
| Well depth | 4,000 m |
| Geothermal gradient | 40 K/km |
| Mass flow rate | 5.00 kg/s |
| Modelled outlet temperature | 58.46 °C |
| Gross thermal power | 803.78 kW |
| Pumping power | 10.63 kW |
| Net heat-equivalent power | 793.16 kW |

At a geothermal gradient of 20 K/km, increasing well depth from 1,000 m to 2,000 m shifted the best tested circulation flow rate from 3.25 kg/s to 4.50 kg/s.

These findings demonstrate the importance of optimizing operational parameters in response to subsurface conditions.

## Numerical Verification

Version 1.1 introduces refined spatial discretization and analytical verification across the entire parameter space.

| Verification metric | Result |
|---|---:|
| Spatial step size | 1 m |
| Configurations verified | 2,431 |
| Maximum relative numerical error | 0.090777% |
| Numerical accuracy criterion | 0.1% |
| Verification pass rate | 100% |
| Missing values | 0 |
| Duplicate configurations | 0 |

Additional verification procedures include grid convergence testing, physical consistency checks, energy equation verification, and preliminary literature benchmarking.

Numerical verification does not constitute experimental or field-scale validation.

## Model Scope and Limitations

The current model represents a simplified thermal-hydraulic investigation of a coaxial geothermal well.

It assumes constant water properties and a prescribed geothermal temperature profile. Heat extraction is modelled along the downward flow path, while hydraulic pressure losses are calculated for both downward and upward circulation.

Return-path heat exchange and long-term reservoir thermal depletion are not explicitly resolved.

Net heat-equivalent power is defined as gross thermal power minus pumping power. It does not represent net electrical generation.

Optimization results represent the best configurations within the tested parameter space, rather than unrestricted global optima.

## Repository Contents

| File | Description |
|---|---|
| README.md | Research overview and findings |
| geothermal_model.ipynb | Python computational model, Version 1.1 |
| simulation_results.csv | Complete dataset of 2,431 configurations |
| requirements.txt | Python dependencies |
| REPRODUCIBILITY.md | Model execution instructions |
| CHANGELOG.md | Model development and version history |

Documentation files are being prepared as part of the repository development.

## Future Research Extensions

- Influence of working fluid composition
- Temperature-dependent fluid properties
- Real-world petroleum well case study
- Long-term thermal performance
- Interactive geothermal simulation platform

## Research Interests

Petroleum engineering, chemical engineering, geothermal energy, thermodynamics, heat transfer, computational modelling, and sustainable energy systems.
