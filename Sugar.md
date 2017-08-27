A Sugar is defined in JSON as follows:

```json
{
  "id": "CLOVER_HONEY",
  "combined_sugars_total_pct": 0.794,
  "density__kg_per_m3": 1.423
}
```

* `id` must be unique and also paired to the string resource name associated with this Sugar, for translation purposes. ([see below](#key))
* `combined_sugars_total_pct` is the total amount of sugar percent by volume or by mass ([see below](#combined_sugars_total_pct))
* `density__kg_per_m3`, optional, is the [density][a4] of the sugar, as mass per unit volume: ![f9] ([see below](#density__kg_per_m3))

## `id`
When defining the `id`:
1. Pick an `id` that describes the `Sugar`. As a naming convention, the `id` should be in all capitals, underscores are used to separate words, and two underscores are used to separate the type and kind.
   
    Examples:
    * "clover honey" -> `HONEY__CLOVER`
    * "Welch's Grape Juice" -> `WELCHS_GRAPE_JUICE`
    * "maple sap" -> `MAPLE_SAP`
1. Ensure the `id` chosen is unique among the other `Sugar` definitions. This value is used as the primary key in the database table.
2. Add an entry in the string resources file at `Must-Watch-Android/app/src/main/res/values/strings.xml`, using the `Sugar`'s `id` value as the `name` attribute, and the XML node's value as the human-readable string:
    ```xml
    <string name="CLOVER_HONEY">clover honey</string>
    ```
3. Run the unit tests to ensure the database loads the new sugar definition correctly.

## `combined_sugars_total_pct`
To find the total sugar percentage of an ingredient, `combined_sugars_total_pct`, we need to find the mass concentration, ![f1] using this formula:

![f2]

Recall that volume is in liters, mass is in kilograms.

For more information, refer to the Wikipedia article on [mass concentration][a2].

### Example 1: percent sugar content in liquids ![f7]
Using [Welch's Grape Juice][a1] as an example, the nutrition label shows that sugars from carbohydrates are
36g per 240ml serving. We need to convert these units into liters and kilograms, then put it into the formula:

![f3]

![f4]

### Example 2: percent sugar content in masses ![f8]
Take [Gunter's Pure Clover Honey](https://www.amazon.com/Gunters-Pure-Clover-Honey-Bears/dp/B00LXF0X12). The serving size is 1 Tbsp (21g), and the sugars are listed as 16g. Using 21g in the denominator, and converting both values to kg:

![f5]

![f6]


## `density__kg_per_m3`
Density can be measured using a hydrometer, or if you're lazy, then try to find it online.

This value is used to convert from volume to mass for sugars that are viscous, like honey, that are commonly measured in both volume and mass units. If this value is not provided, it is assumed that this sugar is measured in mass units.

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\rho_i
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\rho_i=\frac{m_i}{V}
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=\rho_i=\frac{0.036}{0.240}
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=\rho_i=0.15
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=\rho_i=\frac{0.016}{0.021}
[f6]: http://chart.apis.google.com/chart?cht=tx&chl=\rho_i=0.762
[f7]: http://chart.apis.google.com/chart?cht=tx&chl=\frac{m}{V}
[f8]: http://chart.apis.google.com/chart?cht=tx&chl=\frac{m}{m}
[f9]: http://chart.apis.google.com/chart?cht=tx&chl=\rho=\frac{kg}{m^3}
[a1]: https://www.amazon.com/Welchs-Manischewitz-Kosher-Grape-Ounces/dp/B01D86W3VG/
[a2]: https://en.wikipedia.org/wiki/Mass_concentration_(chemistry)
[a3]: https://www.perkinelmer.com/lab-solutions/resources/docs/APP_Analysis-of-Sugars-in-Honey-012101_01.pdf
[a4]: https://en.wikipedia.org/wiki/Density