Sugars are defined in JSON as follows:

```
{
    "key": "CLOVER_HONEY",
    "name": "honey, clover",
    "combined_sugars_total_pct": 0.794,
    "sucrose_pct": 0.013,
    "fructose_pct": 0.382,
    "glucose_pct": 0.313,
    "maltose_pct": 0.071,
    "polysaccharides_pct": 0.015,
    "density__kg_per_m3": 1.423
  },
```

To find the total sugar percentage of an ingredient, we need to find the mass concentration, ![f1] using this formula:

![f2]

Recall that volume is in liters, mass is in kilograms.

Using an example from [the nutrition label of grape juice][a1], we see that carbohydrates are
38g per 240ml serving. We need to convert these units into liters and kilograms, then put it into the formula:

![f3]

![f4]

For more information, refer to the Wikipedia article on [mass concentration][a2].

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\rho_i
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\rho_i=\frac{m_i}{V}
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=\rho_i=\frac{0.038}{0.240}
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=\rho_i=0.15833
[a1]: https://www.fatsecret.com/calories-nutrition/welchs/100%25-grape-juice
[a2]: https://en.wikipedia.org/wiki/Mass_concentration_(chemistry)