# Reproducibility Guide

## Computational Environment

The Second Life geothermal model was developed using Python in Google Colab.

## Running the Model

1. Download geothermal_model.ipynb from this repository.
2. Open https://colab.research.google.com/
3. Select File > Upload notebook.
4. Upload geothermal_model.ipynb.
5. Select Runtime > Run all.
6. Allow all computational cells to complete.

## Baseline Configuration

| Parameter | Value |
|---|---:|
| Well depth | 2,500 m |
| Geothermal gradient | 30 K/km |
| Mass flow rate | 3.00 kg/s |
| Surface temperature | 20 °C |
| Injection temperature | 20 °C |
| Pump efficiency | 80% |
| Spatial step size | 1 m |

## Expected Outputs

- Thermal resistance distribution
- Geothermal temperature profiles
- Thermal and hydraulic power calculations
- Parameter sensitivity plots
- Combined parameter heatmaps
- Best tested circulation flow rates
- Numerical convergence results
- Preliminary literature benchmarking

## Dataset Verification

The combined parameter investigation contains 2,431 configurations and nine columns.

The maximum relative numerical error against the analytical solution is approximately 0.090777%.

All 2,431 configurations satisfy the numerical accuracy criterion of 0.1%.

## Exporting Results

The notebook includes functionality to export the combined simulation results as a CSV file.

The repository's simulation_results.csv contains the Version 1.1 results.

## Limitations

The model represents a simplified thermal-hydraulic system with constant fluid properties and a prescribed geothermal temperature profile.

Numerical verification does not constitute experimental validation.

The notebook was executed in Google Colab. Exact software dependency versions and execution in other environments have not yet been independently verified.
