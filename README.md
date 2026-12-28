# Actuarial Pricing Engine: Classification Ratemaking

## Overview

This repository contains a dynamic, interactive Excel-based pricing engine. The tool calculates the indicated premium per exposure for multiple risk classes based on historical loss experience, providing a fully transparent and auditable trail from raw data to the final indicated rate.

## Features

* **Interactive Dashboard:** Users can select a specific risk class from a dropdown menu, which dynamically updates all underlying tables, charts, and final premium indications.

* **Loss Development:** Automatically aggregates historical incurred losses by accident year and calculates link ratios, arithmetic average age-to-age factors, and Cumulative Development Factors (CDFs) to project ultimate losses.

* **Trend Projection:** Applies frequency and severity trends to project historical ultimate losses to the future proposed policy year (which the user selects from the dropdown year list).

* **Credibility Blending:** Applies the Square Root Rule (using an industry-standard 1,082 claims for full credibility) to blend the target class's pure premium with the overall all-class pure premium as the complement.

* **Expense Loading:** Incorporates variable expenses, fixed expenses, and profit/contingency provisions to output the final indicated premium per exposure.

## Files in this Repository

* `PremiumCalc_Actuarial_Pricing_Engine.xlsx`: The main interactive Excel workbook containing the dashboard, actuarial calculations, and final indications.

* `classification_ratemaking_project_data.csv`: The raw historical loss, exposure, and expense data driving the engine.

## Actuarial Methodology

1. **Loss Development:** The chain ladder method is applied to incurred losses. A tail factor of 1.000 is selected for the 60-to-Ultimate period.

2. **Trend:** The model projects from the midpoint of each historical Accident Year to the average loss date of the proposed policy year, compounding both annual frequency and severity trends. The average loss date is the end of the policy year, assuming 12-month policies written evenly through the year. This can be changed with the "Extra trend years" input on the Trend Projection tab. Projected losses include a loss adjustment expense (LAE) provision.

3. **Credibility:** $Z = \min\left(1.0, \sqrt{\frac{\text{Reported Claims}}{1082}}\right)$. The complement of credibility is the All-Class pure premium.

4. **Premium Indication:** The final rate is calculated as:
   `Indicated Rate = (Credibility Weighted Pure Premium + Fixed Expenses) / (1 - Variable Expenses - Profit)`

## How to Use

1. Download the `PremiumCalc_Actuarial_Pricing_Engine.xlsx` file from this repository.

2. Open the file in Microsoft Excel.

3. Navigate to the **Pricing Engine** tab.

4. Change the target risk class using the dropdown menu.
   
5. Select the Policy year.

6. Observe how the items below automatically recalculate based on the selected class and policy year.
   - **Credibility factor (Z)**
   - **Final indicated premium**
   - **Development triangle** (from the development tab or select from left sided list)
   - **Trend factors** (from the trend factor tab or select from the left sided list)

## Worked Example

Class A (Preferred Urban), policy year 2027:

| Item | Value |
|---|---|
| Credibility factor (Z) | 100% |
| Credibility weighted pure premium | $593.22 |
| Fixed expense | $55.00 |
| Permissible loss ratio | 71% |
| **Indicated premium** | **$912.99** |
| Current premium | $780.00 |
| Indicated change | +17.05% |

## Limitations

* The raw data does not identify catastrophe losses, so no separate catastrophe load is included.
* The 1,082-claim standard is based on claim frequency only. It does not reflect variation in claim size.
* The complement of credibility is the all-class pure premium, which is not adjusted for differences between classes. This affects Classes E and F, which have less than 100% credibility.

*Disclaimer: This project was built for educational/demonstration purposes to showcase classification ratemaking techniques.*
