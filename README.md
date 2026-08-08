# The Great Gatsby Curve: Replication and Extension

Replicating and extending the key findings from:

> Corak, M. (2013). "Income Inequality, Equality of Opportunity, and Intergenerational Mobility." *Journal of Economic Perspectives*, 27(3): 79–102.

## Approach

The original paper plots Gini coefficients against intergenerational earnings elasticity (IGE) for 13 OECD countries. Since no public database provides methodologically comparable cross-country earnings IGE, we use the World Bank's **Global Database on Intergenerational Mobility (GDIM, 2023)**, which estimates educational persistence (BETA) with consistent methodology across 153 economies.

Key methodological improvements over the original:

- Consistent estimation across all countries (GDIM)
- Publicly available, fully reproducible data pipeline
- Proper time alignment (Gini matched to cohort's childhood period)
- HC3 heteroskedasticity-robust standard errors
- Influence diagnostics (Cook's distance)
- Separate OECD / full-sample analyses

## Main Results

### Educational Gatsby Curve — Full Sample (141 countries)

![Educational Gatsby Curve](output/fig1_educational_gatsby_curve_all.png)

- **R² = 0.035, p = 0.018** — statistically significant positive relationship
- Countries with higher income inequality tend to have lower educational mobility

### Educational Gatsby Curve — OECD Only (35 countries)

![OECD Only](output/fig2_gatsby_oecd_only.png)

- **R² = 0.070, p = 0.050** — marginally significant within OECD
- More comparable to the original Corak (2013) sample scope

### Robustness: Alternative Mobility Measures

![Robustness](output/fig3_robustness_measures.png)

The Gatsby Curve holds across different measures of intergenerational mobility: regression coefficient (BETA), Pearson correlation (COR), and absolute upward mobility (MU050).

### Cohort Comparison

![Cohort Comparison](output/fig4_cohort_comparison.png)

The relationship is stable across generations (1960s cohort vs 1980s cohort), confirming temporal robustness.

### Benchmark: Corak (2013) Original

![Corak Original](output/fig5_corak_original_benchmark.png)

The original 13-country earnings-based Gatsby Curve (R² = 0.518) serves as benchmark. The higher R² reflects the smaller, more homogeneous sample and the use of earnings IGE rather than educational persistence.

## Data Sources

| Data | Source | Period |
|------|--------|--------|
| Educational mobility (BETA) | [GDIM, World Bank 2023](https://datacatalog.worldbank.org/search/dataset/0050771/) | Cohorts 1960s & 1980s |
| Gini coefficient | [World Development Indicators API](https://data.worldbank.org/indicator/SI.POV.GINI) | 1979–1992 / 1993–2007 |

## How to Run

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook gatsby_curve_replication.ipynb
```

The notebook will automatically download GDIM data and fetch Gini coefficients from the World Bank API.

## References

- Corak, M. (2013). "Income Inequality, Equality of Opportunity, and Intergenerational Mobility." *Journal of Economic Perspectives*, 27(3): 79–102.
- van der Weide, R., Lakner, C., Mahler, D.G., Narayan, A., Gupta, R. (2024). "Intergenerational mobility around the world: A new database." *Journal of Development Economics*, 166.
- Narayan, A. et al. (2018). *Fair Progress? Economic Mobility Across Generations Around the World.* World Bank.
