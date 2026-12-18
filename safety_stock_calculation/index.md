---
layout: default
---
# OM 620 - Inventory Safety Stock Calculation

For most organizations, inventory management is one of the most critical operational tasks. Inventory management is the task of understanding, managing, and maintaining quantities of inventory. This management task often involves analytical undertakings, such as inventory forecasting, determining optimal order quantities, supplier selection, and warehouse optimization, among others.

To make data-driven decisions, inventory managers often deal with an excessive amount of raw, uncleaned, and disjointed data that needs to be cleaned, harmonized, and standardized before undertaking any analysis.

These assignments tackle the analytical challenges of calculating the safety stock value for individual stock-keeping units (SKUs) that are designated as make-to-stock inventory type.

Files containing this can be found [in my OM-620 repository](https://github.com/morris-sam/OM-620).

The transactional data and metadata are stored in the `Data` folder, and the assignments are stored in the `Notebook` folder. These have been tested on Python 3.14.10 with no issues.

Needed Python packages: Pandas and SciPy.

## Assignment 1:

This assignment deals with cleaning the provided data, largely those that seemed anomalous or were missing values.

### Step 1: DataFrame Formatting

One of the first things I noticed was that the provided file didn't follow a standard column-naming convention. The first step was changing them to all be in lowercase text, with underscores in place of spaces.

### Step 2: Data Inspection

Within the data, some of the values seemed out of the ordinary and beyond what would be reasonable.

For instance: in the `lead_time` column, there were 10 rows with values of 2800 days, while the next largest was 28. This was assumed to be typo, and fixed.

A full list of those anomalies is below:

| Column Name      | What was weird?                                                | Number of Entries | Change Made                                          |
|:-----------------|:---------------------------------------------------------------|:------------------|:-----------------------------------------------------|
| `lead_time`      | There were values up to 2800 days, with the next highest at 28 | 10                | Replaced these values with "28", assuming a misinput |
| `unit_price`     | Prices were negative in certain cases                          | 10                | Replace these values with their absolute value       |
| `order_quantity` | Quantities were negative in certain cases                      | 40,358            | Replaces these values with their absolute value      |

### Step 3: `NaN` Values

Within the data, some of the areas were empty or didn't provide a value. This step involved going through and filling them in.

| Column Name          | Number of Entries | Change Made            |
|:---------------------|:------------------|:-----------------------|
| `sku_number`         | 170               | Replaced with "Missing"|
| `inventory_type`     | 9,389             | Replaced with "Missing"|
| `stocking_type`      | 21,555            | Replaced with "Missing"|
| `manufacturing_site` | 152,425           | Replaced with "Missing"|
| `division_code`      | 54,888            | Replaced with "Missing"|

### Step 4: Extracting Country Values

To apply broader breakdowns, a `country` column was added. This involved taking the first two characters of the manufacturing site, and mapping them to their country.

| Site Code | Country       |
|:----------|:--------------|
| US        | United States |
| PL        | Poland        |
| CA        | Canada        |
| JP        | Japan         |

### Step 5: Helpful Information

Filtering by finished goods in the "make to stock" category in the provided data, there were some insights gained:
- 368 unique SKUs
- 20 unique manufacturing sites
- 55 divisions
- Top 10 Transactions by Order Quantity:

|        | sku_number | inventory_type | stocking_type | lead_time | unit_price  | manufacturing_site | division_code | transaction_date | order_quantity | country       |
|:-------|:-----------|:---------------|:--------------|:----------|:------------|:-------------------|:--------------|:-----------------|:---------------|:--------------|
| 754319 | BB9C0690   | FG             | MTS           | 28        | 1008.318397 | CA-B0              | 0377          | 2025-11-18       | 187            | Canada        |
| 580937 | CF2CC8C3   | FG             | MTS           | 28        | 1002.957757 | US-B4              | B21F          | 2025-03-22       | 185            | United States |
| 275864 | DB131462   | FG             | MTS           | 28        | 1008.340512 | CA-66              | 9B75          | 2024-01-21       | 184            | Canada        |
| 633945 | 3F4A5F06   | FG             | MTS           | 28        | 995.386175  | JP-41              | 15DF          | 2025-06-04       | 184            | Japan         |
| 464404 | 033E32E7   | FG             | MTS           | 28        | 1028.834974 | Missing            | ACA9          | 2024-10-11       | 183            | Missing       |
| 251602 | 6045B663   | FG             | MTS           | 28        | 1003.757536 | CA-66              | ACA9          | 2023-12-18       | 182            | Canada        |
| 411599 | 8126FFFD   | FG             | MTS           | 28        | 994.687522  | US-B4              | 15DF          | 2024-07-28       | 181            | United States |
| 390349 | 6AC708C5   | FG             | MTS           | 28        | 1003.846519 | Missing            | 6E75          | 2024-06-29       | 180            | Missing       |
| 313649 | 5FFD6CCA   | FG             | MTS           | 28        | 1002.300571 | Missing            | 5E37          | 2024-03-13       | 180            | Missing       |
| 520992 | DC202113   | FG             | MTS           | 28        | 1005.729106 | Missing            | 81FE          | 2024-12-28       | 180            | Missing       |

- Bottom 10 Transactions by Order Quantity:

|        | sku_number | inventory_type | stocking_type | lead_time | unit_price  | manufacturing_site | division_code | transaction_date | order_quantity | country       |
|:-------|:-----------|:---------------|:--------------|:----------|:------------|:-------------------|:--------------|:-----------------|:---------------|:--------------|
| 195318 | 4F93CAC8 | FG | MTS | 14 | 56.314900 | CA-66 | F072 | 2023-09-30 | 0 | Canada |
| 373092 | 08E3F51E | FG | MTS | 14 | 55.700767 | Missing | 15DF | 2024-06-05 | 0 | Missing |
| 308706 | 7DEC4A08 | FG | MTS | 14 | 54.334138 | CA-66 | 8399 | 2024-03-07 | 0 | Canada |
| 178878 | 52A9D74A | FG | MTS | 28 | 89.910219 | US-B4 | Missing | 2023-09-07 | 0 | United States |
| 775104 | AE2A3CDD | FG | MTS | 28 | 99.031676 | US-B4 | 15DF | 2025-12-17 | 0 | United States |
| 24207 | 95300788 | FG | MTS | 21 | 201.236807 | Missing | ACA9 | 2023-02-03 | 0 | Missing |
| 131461 | 24F5BE96 | FG | MTS | 14 | 38.715746 | US-B4 | ACA9 | 2023-07-03 | 0 | United States |
| 663894 | 06CE2AE2 | FG | MTS | 21 | 189.083614 | US-B4 | A8D6 | 2025-07-15 | 0 | United States |
| 241719 | 63327FD9 | FG | MTS | 14 | 46.756394 | CA-66 | 0377 | 2023-12-04 | 0 | Canada |
| 131405 | 895AA5DA | FG | MTS | 14 | 56.655244 | JP-41 | 15DF | 2023-07-03 | 0 | Japan |

- Top 10 Transactions by Sales Value:

|        | sku_number | inventory_type | stocking_type | lead_time | unit_price  | manufacturing_site | division_code | transaction_date | order_quantity | sales_value | country |
|:-------|:-----------|:---------------|:--------------|:----------|:------------|:-------------------|:--------------|:-----------------|:---------------|:--------------|:--------------|
| 754319 | BB9C0690 | FG | MTS | 28 | 1008.318397 | CA-B0 | 0377 | 2025-11-18 | 187 | 188555.540274 | Canada |
| 464404 | 033E32E7 | FG | MTS | 28 | 1028.834974 | Missing | ACA9 | 2024-10-11 | 183 | 188276.800322 | Missing |
| 580937 | CF2CC8C3 | FG | MTS | 28 | 1002.957757 | US-B4 | B21F | 2025-03-22 | 185 | 185547.185076 | United States |
| 275864 | DB131462 | FG | MTS | 28 | 1008.340512 | CA-66 | 9B75 | 2024-01-21 | 184 | 185534.654155 | Canada |
| 633945 | 3F4A5F06 | FG | MTS | 28 | 995.386175 | JP-41 | 15DF | 2025-06-04 | 184 | 183151.056261 | Japan |
| 251602 | 6045B663 | FG | MTS | 28 | 1003.757536 | CA-66 | ACA9 | 2023-12-18 | 182 | 182683.871515 | Canada |
| 520992 | DC202113 | FG | MTS | 28 | 1005.729106 | Missing | 81FE | 2024-12-28 | 180 | 181031.239026 | Missing |
| 390349 | 6AC708C5 | FG | MTS | 28 | 1003.846519 | Missing | 6E75 | 2024-06-29 | 180 | 180692.373340 | Missing |
| 313649 | 5FFD6CCA | FG | MTS | 28 | 1002.300571 | Missing | 5E37 | 2024-03-13 | 180 | 180414.102792 | Missing |
| 187693 | AE908C0E | FG | MTS | 28 | 1013.553887 | US-B4 | 6E75 | 2023-09-19 | 178 | 180412.591878 | United States |

- Bottom 10 Transactions by Sales Value:

|        | sku_number | inventory_type | stocking_type | lead_time | unit_price | manufacturing_site | division_code | transaction_date | order_quantity | sales_value | country |
|:-------|:-----------|:---------------|:--------------|:----------|:-----------|:-------------------|:--------------|:-----------------|:---------------|:------------|:--------------|
| 99046 | 6622FAFA | FG | MTS | 21 | 188.067289 | Missing | ACA9 | 2023-05-19 | 0 | 0.0 | Missing |
| 269222 | DF95A8C1 | FG | MTS | 14 | 41.688953 | CA-66 | 6E75 | 2024-01-12 | 0 | 0.0 | Canada |
| 715590 | C41A76FF | FG | MTS | 21 | 220.115701 | US-E8 | 219B | 2025-09-25 | 0 | 0.0 | United States |
| 550456 | 0DC49275 | FG | MTS | 21 | 200.509633 | CA-66 | 0377 | 2025-02-07 | 0 | 0.0 | Canada |
| 550413 | ACA04B5A | FG | MTS | 21 | 216.116541 | US-B4 | 0377 | 2025-02-07 | 0 | 0.0 | United States |
| 78880 | B8B321BD | FG | MTS | 21 | 207.393994 | CA-DC | D66F | 2023-04-20 | 0 | 0.0 | Canada |
| 688836 | 2A5AEC93 | FG | MTS | 14 | 55.130373 | CA-B0 | 6E75 | 2025-08-19 | 0 | 0.0 | Canada |
| 269221 | F0A2CF0A | FG | MTS | 14 | 53.872133 | Missing | B21F | 2024-01-12 | 0 | 0.0 | Missing |
| 208281 | 107FFFBD | FG | MTS | 28 | 99.303738 | PL-9D | 6E75 | 2023-10-18 | 0 | 0.0 | Poland |
| 269635 | B9904F9A | FG | MTS | 14 | 43.149588 | US-B4 | 5E37 | 2024-01-12 | 0 | 0.0 | United States |

## Assignment 2:

This assignment calculated the safety stock for "make to stock" SKUs based on the transformed data from the previous assignment. Service levels of 75%, 90%, and 95% were used.

### Step 1: Required Transformation

The original data set was aggregated to display the minimum, maximum, average, median, variance, standard deviation, and average lead time of each SKU. Below is a sample of that data:

| | sku_number | min_qty | max_qty | avg_qty | median_qty | variance_qty | std_qty | avg_lead_time |
|:--|:-----------|:--------|:--------|:-----------|:-----------|:-------------|:--------|:--------------|
| 0 | 00234778 | 0 | 36 | 9.117647 | 7.0 | 58.679091 | 7.660228 | 14.000000 |
| 1 | 01517B90 | 24 | 169 | 100.552604 | 100.0 | 420.922537 | 20.516397 | 28.000000 |
| 2 | 020287B4 | 0 | 77 | 24.360577 | 22.0 | 273.990153 | 16.552648 | 21.000000 |
| 3 | 02144443 | 13 | 167 | 99.677966 | 101.0 | 409.478645 | 20.235579 | 28.000000 |
| 4 | 0273F5A5 | 0 | 86 | 23.654639 | 21.5 | 281.229255 | 16.769891 | 21.000000 |

### Step 2: Safety Stock Calculation

Using the safety stock formula "SS = z<sub>∝</sub> * σ<sub>D</sub> * √L" where ∝ is the service level coefficient, σ<sub>D</sub> is the demand's standard deviation, and L is lead time, the safety stock for 75%, 90%, and 95% customer satisfaction was calculated for each SKU.

|   | sku_number | min_qty | max_qty | avg_qty | median_qty | variance_qty | std_qty | avg_lead_time | safety_stock_75 | safety_stock_90 | safety_stock_95 |
|:--|:-----------|:--------|:--------|:-----------|:-----------|:-------------|:--------|:--------------|:----------------|:----------------|:----------------|
| 0 | 00234778 | 0 | 36 | 9.117647 | 7.0 | 58.679091 | 7.660228 | 14.000000 | 19.332190 | 36.731765 | 47.144710 |
| 1 | 01517B90 | 24 | 169 | 100.552604 | 100.0 | 420.922537 | 20.516397 | 28.000000 | 73.224339 | 139.128528 | 178.569533 |
| 2 | 020287B4 | 0 | 77 | 24.360577 | 22.0 | 273.990153 | 16.552648 | 21.000000 | 51.162585 | 97.210507 | 124.768336 |
| 3 | 02144443 | 13 | 167 | 99.677966 | 101.0 | 409.478645 | 20.235579 | 28.000000 | 72.222081 | 137.224207 | 176.125363 |
| 4 | 0273F5A5 | 0 | 86 | 23.654639 | 21.5 | 281.229255 | 16.769891 | 21.000000 | 51.834063 | 98.486336 | 126.405844 |

### Step 3: Safety Stock Distribution

Now that the safety stock is calculated, there were some insights that could be gained from this information.

- SKU with the largest safety stock:

| |  sku_number | min_qty | max_qty | avg_qty | median_qty | variance_qty | std_qty | avg_lead_time | safety_stock_75 | safety_stock_90 | safety_stock_95 |
|:----|:------------|:--------|:--------|:----------|:-----------|:-------------|:----------|:--------------|:----------------|:----------------|:----------------|
| 484 | F39BBC11 | 0 | 161 | 77.029494 | 91.0 | 1900.860374 | 43.598857 | 26.487844 | 151.346982 | 287.563988 | 369.084382 |

- SKU with the smallest safety stock:

| | sku_number | min_qty | max_qty | avg_qty | median_qty | variance_qty | std_qty | avg_lead_time | safety_stock_75 | safety_stock_90 | safety_stock_95 |
|:----|:-----------|:--------|:--------|:---------|:-----------|:-------------|:---------|:--------------|:----------------|:----------------|:----------------|
| 90 | 2462CBBC | 0 | 22 | 7.840426 | 7.0 | 24.84523 | 4.984499 | 14.0 | 12.579428 | 23.901305 | 30.676993 |

- Average safety stock for each satisfaction level:

| 75% | 90% | 95% |
|:------------------|:------------------|:------------------|
| 50.92783897479995 | 96.76448270560736 | 124.1958689900739 |

### Step 4: Quantile Based Safety Stock

With the previous steps, demand was assumed to be normally distributed. However, there are cases where it isn't. This step examines the safety stock based on daily quantile levels of 75%, 90%, and 95%.

This was done using the `mquantiles` function of the `scipy.stats.mstats` package.

The safety stock calculations were changed as a result, since a non-normal distribution can be more risky, and requires more inventory to satisfy customer satisfaction.

A sample of the new data is provided below:

| | sku_number | safety_stock_75 | safety_stock_90 | safety_stock_95 |
|:----|:-----------|:----------------|:----------------|:----------------|
| 5 | 030D6C59 | 656.00 | 824.0 | 927.00 |
| 252 | 7B294AD6 | 651.00 | 803.7 | 909.80 |
| 184 | 58C39130 | 467.00 | 597.7 | 693.35 |
| 283 | 91F6F23F | 455.75 | 604.6 | 692.90 |
| 494 | F8B91C1B | 471.00 | 618.0 | 692.40 |
