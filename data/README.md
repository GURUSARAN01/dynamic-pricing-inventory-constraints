# Simulation data

This project does not require an external dataset. The notebook generates synthetic customer arrivals and purchases from hardcoded logistic demand functions plus Gaussian noise.

## Generated files

When run from `notebooks/`, the cleaned notebook creates `data/generated/` and may write:

- `all_output.csv`
- `results.csv`
- `results_with_z_opt.csv`
- `results_type_1.csv`
- `results_type_2.csv`
- `results_type_1_with_z_opt.csv`
- `results_type_2_with_z_opt.csv`

The files contain combinations of customer identifier, offered price, purchase indicator, customer type, aggregated demand, and revenue depending on the output.

Generated CSVs are ignored because they can be recreated and may be large or vary with assumptions. This README remains tracked.

## Reproducibility

The cleaned notebook sets `RANDOM_STATE = 42`, passes it to supported model operations, and seeds NumPy. Reproducibility still depends on library versions and execution order. The historical embedded outputs came from the unseeded source run and will not necessarily match a clean run.
