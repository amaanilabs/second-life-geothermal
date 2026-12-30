# Changelog

## Working fluid extension — December 30, 2026

- Added ten fluid configurations: pure water and 5, 10 and 20 wt% aqueous propylene glycol, ethylene glycol and sodium chloride.
- Generated exact thermophysical property inputs using CoolProp 8.2.0 at 20 °C and 101,325 Pa.
- Screened the flow grid using Reynolds and Prandtl number criteria; limited matched comparisons to 4.00–5.00 kg/s.
- Completed 7,150 additional parameter simulations; all meet the 0.1% analytical relative temperature error criterion, with no missing values or duplicate configurations.
- Added matched pure-water comparisons. Identified 39 small modelled improvements for saline mixtures; maximum gain +0.7559% (approximately 0.197 kW). These results are not experimental validation.
- Expanded the interactive simulator to support both model modes, working fluid selection and matched-condition comparison. Browser calculations were cross-checked against all 9,581 exported configurations.

## Version 1.1 — December 30, 2026

- Reduced the original water model's spatial step from 2 m to 1 m.
- Regenerated all 2,431 combined parameter configurations.
- Extended analytical verification to the complete original parameter space; the maximum relative numerical error decreased from 0.181571% to 0.090777%.
- All 2,431 configurations meet the 0.1% numerical accuracy criterion.
- Preserved key best-tested-flow findings and added a browser-based interactive simulator.
- The physical assumptions of the original simplified model remain unchanged.

## Version 1.0

- Developed the initial thermal-hydraulic model and combined parameter investigation.
- Implemented sensitivity analyses and parameter optimization.
- Introduced numerical verification and preliminary literature benchmarking.
