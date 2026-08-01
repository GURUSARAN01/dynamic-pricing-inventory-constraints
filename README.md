# Dynamic Pricing under Inventory Constraints

An academic simulation of price learning for two customer types over a finite horizon with limited inventory. The project is presented neutrally and does not claim official completion for any company.

## Business problem and objective

The simulation seeks prices that generate revenue while learning uncertain, price-dependent purchase probabilities and avoiding stock exhaustion. For customer type `x`, price `p`, estimated demand `D_x(p)`, and inventory value `z`, exploration compares adjusted values of the form:

```text
(p - z) * D_x(p)
```

Raw revenue is `price * units sold`; the notebook also reports an adjusted figure `(price - z) * units sold`. The inventory constraint is enforced operationally by decrementing realised purchases and stopping below a heuristic safety threshold. This is not a proof of optimality or production validity.

## Demand learning and policy flow

1. Generate synthetic purchases from logistic demand functions with Gaussian noise.
2. Explore random prices for Reserved (type 1) and Preemptive (type 2) customers.
3. Estimate empirical demand, a scalar dual value, and adjusted-revenue-maximising prices.
4. Narrow each price grid around its estimated optimum over six exploration subphases.
5. Fit LightGBM demand classifiers to the exploration data. A random-forest alternative is implemented but not used by the active policy.
6. Compare estimated future demand with remaining inventory.
7. Hold prices when inventory is sufficient; otherwise test upper/lower price bounds and use a `theta` allocation heuristic to update prices.
8. Decrement inventory by realised purchases, aggregate revenue/demand, and compare with an ex-post price benchmark.

The dual value acts as a shadow-price-like adjustment for scarce inventory. In this implementation it is learned during exploration and then remains constant during exploitation; there is no online Phase 2 dual update.

## Verified parameters

| Parameter | Value in notebook |
|---|---:|
| Customer types | 2 |
| Initial inventory | 10,000 units |
| Horizon | 100 days / 100 instances |
| Customers per price setting | 100 |
| Price points per grid | 5 |
| Type 1 initial grid | 3,000 to 7,000 |
| Type 2 initial grid | 1,000 to 5,000 |
| Exploration allocation | 30 days |
| Exploration subphases | 6 |
| Reconstructed seed | 42 |

The active logistic demand sensitivities are `k=0.001` for type 1 and `k=0.04` for type 2. Noise standard deviations are also hardcoded in the simulation and documented in code.

## Historical stored outputs

The source run stored the following summary:

- 9,657 of 10,000 units sold.
- 84 of 100 days used; 343 units and 16 days remained when the safety rule stopped the loop.
- Final prices: 4,395.09 for type 1 and 2,053.53 for type 2.
- Raw revenue: 30,546,118.51.
- Adjusted revenue using the final `z`: 25,482,470.56.
- Heuristic regret percentages without `z`: 10.24% (type 1), 18.38% (type 2).
- Heuristic regret percentages with `z`: 10.16% (type 1), 18.60% (type 2).

These are preserved historical values, not independently reproduced outputs. The original simulation had no global NumPy seed, and the cleaned copy fixes a lower-bound sampling defect and sets seed 42; new runs may differ.

## Benchmark and regret definition

For each customer type, the notebook selects the aggregated price row with maximum observed revenue, scales `(price - z) * demand` by the total number of approaches, and treats that as an ex-post benchmark. Percentage regret is:

```text
100 * (benchmark revenue - actual aggregated revenue) / benchmark revenue
```

This is a heuristic comparison, not a separately simulated oracle policy or a formal regret proof. No negative regret appears in the stored outputs, but the definition should be reviewed before using it as an online-learning claim.

## Generated data and charts

The notebook requires no external dataset. It generates purchase records and result CSVs under `data/generated/`, which is ignored by Git. Important historical plots remain embedded in the notebook. See [data/README.md](data/README.md).

## Repository structure

```text
.
|-- README.md
|-- requirements.txt
|-- data/
|   `-- README.md
|-- images/
|   `-- .gitkeep
|-- notebooks/
|   `-- dynamic_pricing_simulation.ipynb
`-- reports/
    `-- NOTEBOOK_REVIEW.md
```

## Installation and reproduction

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
jupyter lab
```

Open [notebooks/dynamic_pricing_simulation.ipynb](notebooks/dynamic_pricing_simulation.ipynb), restart the kernel, and run all cells in order. Review new CSVs in `data/generated/` and compare the final inventory, revenue, benchmark, and regret values across repeated seeds before drawing conclusions.

## Limitations

- Synthetic results depend on the demand functions, hardcoded parameters, and seed.
- LightGBM is redundantly retrained on unchanged exploration data in each exploitation iteration.
- The Phase 2 dual value is constant.
- The inventory safety rule and `theta` scaling are heuristics.
- The model has customer types but no product-level inventory dimension.
- The stored run predates the reconstruction fixes and was not reproduced.
- This is an educational simulation, not a validated production pricing policy.

## Future improvements

- Fit demand models once per data update rather than once per iteration.
- Specify and test a formal online dual update.
- Compare against fixed-price and clairvoyant simulated policies over repeated seeds.
- Add sensitivity analysis for inventory, horizon, arrival mix, demand curvature, and noise.
- Add assertions for inventory/time feasibility and formalise the regret benchmark.

## Author

GURUSARAN01

See [reports/NOTEBOOK_REVIEW.md](reports/NOTEBOOK_REVIEW.md) for reconstruction and defect details.
