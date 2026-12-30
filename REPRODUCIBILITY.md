# Reproducibility guide

## Computational environment

Both investigations were developed in Python using Google Colab. See [requirements.txt](requirements.txt) for dependencies. CoolProp 8.2.0 was used for the working fluid extension; the exact versions of the other Python libraries in the original execution environment have not been independently verified or pinned.

## Run the original water model (V1.1)

1. Download `geothermal_model.ipynb`.
2. Open <https://colab.research.google.com/>.
3. Upload the notebook under File → Upload notebook.
4. Select Runtime → Run all and allow all cells to finish.
5. If your browser prompts to allow CSV downloads, allow them. Compare the regenerated combined results to `simulation_results.csv`.

The original baseline uses a depth of 2,500 m, gradient of 30 K/km, mass flow of 3 kg/s, surface and injection temperatures of 20 °C, pump efficiency of 80%, and a 1 m spatial integration step.

Expected combined dataset: 13 depths × 11 gradients × 17 flows = 2,431 rows and nine data columns. Expected maximum relative analytical temperature error: approximately 0.090777%.

## Run the working fluid extension

1. Download `Second_Life_Working_Fluid_Extension.ipynb`.
2. Upload it to Google Colab and start with a fresh runtime.
3. Use CoolProp 8.2.0 for reproducing the original fluid properties (the original installation cell may need to specify `!pip install CoolProp==8.2.0`).
4. Run the notebook from the beginning in order. The extension follows the water model and depends on its geometry, rock and material properties, and numerical constants.
5. Confirm the generated property table contains ten compositions. Compare its exact values against `working_fluid_properties.csv`.
6. Confirm the common screened flows are 4.00, 4.25, 4.50, 4.75 and 5.00 kg/s.
7. Rerun the combined investigation before rerunning its matched-condition merge cell; repeated merges without regenerating the base dataframe may create duplicate reference columns.
8. Allow the final CSV downloads and compare the results against `working_fluid_results.csv`.

Fluid properties are fixed at 293.15 K and 101,325 Pa for all extension runs. The mixture codes are `INCOMP::MPG`, `INCOMP::MEG` and `INCOMP::MNA` with mass fractions of 0.05, 0.10 and 0.20. Pure water uses CoolProp's `Water` fluid. These are reference property conditions, not an estimate of actual downhole pressure or local temperature.

Expected dataset: 10 fluids × 13 depths × 11 gradients × 5 shared screened flows = 7,150 rows and 15 columns after the matched-water reference merge. All rows meet the 0.1% analytical relative temperature error criterion; maximum error is approximately 0.090786%. There are no missing values or duplicate configurations in the provided datasets.

Expected matched-condition result: 39 saline-mixture configurations exceed pure water. No glycol mixture exceeds pure water on this tested grid.

## Run the interactive simulator

Download `index.html` and open it directly in a modern browser. It is self-contained. Choose the original V1.1 mode or the working fluid extension, then specify the well depth, gradient, flow and (in extension mode) mixture. Export a scenario as CSV with the download button. The simulator was cross-checked against the original and extension datasets.

## Verification scope

The provided CSV files were independently checked for completeness, duplicates, energy-equation consistency and agreement with the implemented equations. Notebook outputs were generated in Google Colab, and the browser model was tested against both datasets. A separate end-to-end run of the complete final notebooks in a clean environment has not yet been independently confirmed. Numerical agreement with an analytical model does not establish experimental validity.
