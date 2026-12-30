# Second Life: Optimizing Geothermal Energy Recovery from Abandoned Petroleum Wells

**Project lead:** Amaani | AmaaniLabs  
**Research status:** Independent computational engineering research; manuscript in preparation  
**Research models:** V1.1 (water-only) and working fluid extension

## Project overview

Second Life explores the potential of repurposing abandoned petroleum wells for closed-loop geothermal energy recovery. The project uses a simplified coaxial well model to investigate the interplay between subsurface conditions, operational parameters and working fluid properties.

The repository contains two computational investigations, their datasets, reproducibility documentation and a functioning browser-based geothermal simulator. This is an exploratory modelling study, not a field-scale performance prediction or experimentally validated commercial design.

## Research questions

1. How do well depth, geothermal gradient and circulation flow rate affect net heat-equivalent power in a closed-loop geothermal energy recovery system?
2. How do different aqueous working fluid compositions affect heat extraction, pumping requirements and net heat-equivalent power under matched geological and operating conditions?

## Computational investigations

| Parameter | Original V1.1 | Working fluid extension |
|---|---|---|
| Well depth | 1,000–4,000 m in 250 m increments | Same |
| Geothermal gradient | 20–40 K/km in 2 K/km increments | Same |
| Mass flow rate | 1.00–5.00 kg/s in 0.25 kg/s increments | 4.00–5.00 kg/s in 0.25 kg/s increments |
| Fluids | Water (original constant properties) | Pure water and 5, 10 and 20 wt% solutions of propylene glycol, ethylene glycol and sodium chloride |
| Fluid property assumptions | Fixed original water properties | CoolProp 8.2.0 at 20 °C and 101,325 Pa, fixed throughout each run |
| Results | 2,431 configurations | 7,150 configurations |

**Total combined parameter simulations across the two investigations: 9,581.** The water reference in the extension uses CoolProp values, which differ slightly from the original assumed water properties.

The extension uses the five common tested mass flow rates that satisfy the selected screening criteria (annular Reynolds number at least 10,000 and Prandtl number from 0.7 to 160) for all ten fluid configurations. Screening alone does not establish validity for the specific annular geometry.

## Computational methodology

- Geothermal temperature profiling and prescribed formation temperatures
- Conductive thermal resistance and convective heat transfer modelling
- Reynolds, Prandtl and Nusselt numbers
- Forward Euler numerical integration at a 1 m spatial step
- Darcy–Weisbach frictional pressure losses and pumping power
- Parameter sweeps and optimization within the tested parameter space
- Analytical solution comparison, convergence and internal consistency checks

Net heat-equivalent power is gross thermal power minus pumping power. It is **not net electrical generation**.

## Key findings

### Original V1.1 water model

The highest **tested** net heat-equivalent power in the original parameter space is 793.16 kW.

| Parameter | Result |
|---|---:|
| Well depth | 4,000 m |
| Geothermal gradient | 40 K/km |
| Mass flow rate | 5.00 kg/s |
| Modelled downflow-end temperature | 58.46 °C |
| Gross thermal power | 803.78 kW |
| Pumping power | 10.63 kW |
| Net heat-equivalent power | 793.16 kW |

At 20 K/km, increasing the well depth from 1,000 m to 2,000 m shifts the best tested flow rate from 3.25 kg/s to 4.50 kg/s. Some best tested configurations lie at the upper flow boundary; the model does not establish an unrestricted global optimum.

### Working fluid extension

Pure water outperforms all tested glycol solutions at matched conditions within the extension. Saline mixtures have lower net power on average but exceed the water reference in 39 of the 2,145 saline-mixture configurations, all at depths of 1,000–1,250 m.

| 20 wt% solution | Mean net power change vs matched water | Maximum observed change |
|---|---:|---:|
| Ethylene glycol | −1.1363% | −0.6016% |
| Propylene glycol | −1.0510% | −0.7572% |
| Sodium chloride | −2.4263% | **+0.7559%** |

The largest relative improvement above water occurs for 20 wt% sodium chloride at 1,000 m, 20 K/km and 5.00 kg/s: 26.287 kW versus 26.090 kW for water, a gain of approximately 0.197 kW. The small improvement is a model-dependent result, not evidence of real-world superiority. The comparison does not assess corrosion, toxicity, environmental consequences, materials compatibility or commercial feasibility.

A higher fluid temperature is not necessarily associated with greater heat recovery: specific heat capacity, conductivity, density and viscosity jointly affect thermal and hydraulic performance.

## Numerical verification

| Metric | Original V1.1 | Working fluid extension |
|---|---:|---:|
| Configurations | 2,431 | 7,150 |
| Missing values | 0 | 0 |
| Duplicate configurations | 0 | 0 |
| Maximum relative analytical temperature error | 0.090777% | 0.090786% |
| Numerical accuracy criterion | 0.1% | 0.1% |
| Configurations meeting criterion | 2,431/2,431 | 7,150/7,150 |

The browser simulator's calculated outputs were cross-checked against both exported datasets to floating-point precision. These are checks against the simplified computational model, not experimental or field-scale validation.

## Interactive geothermal explorer

Download [index.html](index.html) and open it in a modern web browser. No installation or internet connection is required to run the simulator. It supports both research investigations, interactive inputs, thermal–hydraulic and temperature profiles, working-fluid comparisons, and scenario CSV export.

The hosted simulator link will be added once the repository is publicly released.

## Repository contents

| File | Purpose |
|---|---|
| [geothermal_model.ipynb](geothermal_model.ipynb) | Original V1.1 Python computational notebook |
| [simulation_results.csv](simulation_results.csv) | Original 2,431-configuration dataset |
| [Second_Life_Working_Fluid_Extension.ipynb](Second_Life_Working_Fluid_Extension.ipynb) | Fluid properties and extension model notebook |
| [working_fluid_properties.csv](working_fluid_properties.csv) | Exact fluid property inputs |
| [working_fluid_results.csv](working_fluid_results.csv) | Extension's 7,150-configuration dataset |
| [index.html](index.html) | Interactive browser-based simulator |
| [requirements.txt](requirements.txt) | Python dependencies |
| [REPRODUCIBILITY.md](REPRODUCIBILITY.md) | Execution and verification instructions |
| [CHANGELOG.md](CHANGELOG.md) | Model development history |

## Model scope and limitations

- The model uses constant thermophysical properties and a prescribed geothermal temperature profile.
- Return-path heat exchange, thermal short-circuiting and long-term formation cooling are not explicitly resolved; the reported outlet temperature is the modelled temperature at the end of the annular downflow.
- Convective heat transfer and hydraulic friction are simplified correlations. Applicability to specific annular well geometries and lower-Reynolds-number regimes requires further study.
- The extension's properties are evaluated at reference conditions, not at actual downhole pressures and temperatures.
- Optimization is restricted to the tested discrete grid, and small differences between mixtures may be sensitive to assumptions.
- Numerical verification, internal consistency checks and preliminary literature comparisons do not replace physical or experimental validation.

## Future work

Temperature- and pressure-dependent fluid properties, return-path heat exchange, uncertainty analysis, real-well case studies, materials compatibility and longer-term thermal performance.

## Property data and development

Thermophysical properties for the extension were calculated with [CoolProp 8.2.0](https://coolprop.org/), using its [incompressible fluid correlations](https://coolprop.org/fluid_properties/Incompressibles.html) and pure-water properties. Exact values and reference conditions are documented in the notebook and exported property table.

Computational development, numerical checks, documentation and the interactive interface were supported by AI-assisted coding and review. The notebooks document the model and the calculations executed in Google Colab.

The associated research manuscript is being prepared separately; no journal acceptance or publication is claimed.
