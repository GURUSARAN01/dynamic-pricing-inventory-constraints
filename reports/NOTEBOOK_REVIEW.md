# Notebook Review

## Source selection

Selected source: `source-academic-projects/Project2_Dynamic_pricing_while_inventory_constraints(Vodafone).ipynb`.

The source and backup are byte-identical (SHA-256 `599a463fc7914ddfeb2d19a173ca0c1e1e90ef4244896d4ac205c7c0375fdb49`). Public-facing output uses the neutral title and filename requested in the reconstruction brief.

## Detected problems

- No global NumPy seed; source results depend on uncontrolled stochastic draws.
- More than 66,000 stored stream characters, including repetitive training logs and warnings with a private temporary path.
- LightGBM retrained twice per exploitation iteration on unchanged exploration subsets.
- Lower-bound demand data was constructed from the complete in-iteration record list, so it also contained upper-bound records.
- `calculate_revenue` mutated filtered frame slices and emitted `SettingWithCopyWarning`.
- Phase 2 held the final exploration `z_opt` constant.
- Inventory safety and `theta` scaling are heuristic.
- Output CSVs were written to the notebook's current directory.
- The benchmark/regret formula is an ex-post aggregate heuristic.

## Changes to the copied notebook

- Reorganised the content into the requested twelve-section structure.
- Removed the company name from the public title and filename; the source file itself remains unchanged.
- Consolidated imports and removed a duplicate `train_test_split` import.
- Added `RANDOM_STATE = 42`, seeded NumPy, and reused the constant in supported model operations.
- Added `VERBOSE = False`, routed function-level diagnostic printing through a conditional logger, disabled LightGBM evaluation logging, and removed verbose stored phase streams while retaining concise summaries and plots.
- Redirected generated CSVs to `../data/generated/` and created that relative directory at runtime.
- Copied the frame inside `calculate_revenue` before adding the `revenue` column.
- Corrected lower-bound demand construction to use only records created after `lower_start`.
- Added explicit explanations of the fixed dual, heuristic safety rule, customer-vs-product scope, benchmark, and simulation limitations.

## Non-trivial logic correction

The lower-bound sample correction changes:

```python
df_temp_lower = pd.DataFrame(customer_data, ...)
```

to a slice beginning at the record count immediately before lower-bound sampling. Surrounding comments explicitly describe `df_temp_lower` as lower-bound-only data and use it to compute `D_lower_1` and `D_lower_2`, so excluding earlier upper-bound records is the supported intended behaviour. Stored downstream results were not claimed as results of this corrected code.

## Issues intentionally not changed

- Repeated LightGBM fitting was documented rather than redesigned because changing the training lifecycle would alter the algorithm beyond a clear local defect.
- The dual update, `theta` scaling, inventory threshold, demand functions, noise assumptions, price ranges, and regret formula were preserved.
- No mathematical values were tuned to improve results.

## Execution status

Not fully executed. The simulation is computationally expensive because it retrains LightGBM repeatedly, and its stored results predate the corrected lower-bound sample. Reconstruction therefore preserved historical figures/summaries with explicit caveats and validated notebook structure and code syntax without claiming a reproduced simulation.

## Preserved and removed outputs

Preserved: concise input parameters, final revenue summaries, regret summaries, result previews, and important figures.

Removed: repeated per-price/per-iteration diagnostic streams, LightGBM training logs, pandas warnings, and private temporary paths. No traceback outputs existed.

## Remaining concerns

A future validation run should cache/refit demand models only when their training data changes, assert non-negative inventory and time after every update, compare multiple seeded replications, and formalise both the benchmark and dual update before stronger claims are made.
