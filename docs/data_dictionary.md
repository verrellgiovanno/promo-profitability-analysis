# Data dictionary

Dominick's Finer Foods, carbonated soft drinks, September 1989 to May 1997.
Source: Kilts Center for Marketing, University of Chicago Booth School of Business, for academic research only. The data files are not included in this repository; see `notebooks/01_data_cleaning.ipynb` for the download page.

## 1. Cleaned table: `sales_clean.parquet`

Made by `notebooks/01_data_cleaning.ipynb` and used by `notebooks/02_eda_evidence.ipynb`.

- **One row:** one product in one store in one week, only when it was sold
- **Key:** `STORE` + `product_id` + `WEEK`
- **Size:** 8,761,307 rows, 93 stores, 974 products

**Known before the week?** shows whether a column can be used to predict sales. "Planned" means the store sets it in advance.

| Column | Meaning | Unit or values | Source | Known before the week? |
|---|---|---|---|---|
| `STORE` | store number | number | raw | yes |
| `product_id` | product, after merging barcodes of the same drink | text: item code, size, category, brand | calculated | yes |
| `WEEK` | week number; week 1 starts on 14 September 1989 | 1 to 399 | raw | yes |
| `start` | first day of the week (Thursday) | date | data manual | yes |
| `quarter` | calendar quarter of `start` | for example 1992Q3 | calculated | yes |
| `holiday` | holiday in that week | name, blank if none | data manual | yes |
| `pre_holiday` | holiday in the following week | name, blank if none | calculated | yes |
| `DESCRIP` | product name of the best-selling barcode | text | raw | yes |
| `SIZE` | pack size; `24/12O` is 24 cans of 12 oz | text | raw | yes |
| `brand` | brand, with spellings standardised | text | from the product name | yes |
| `category` | cola, flavoured soda or sparkling water | `cola`, `flavored_soda`, `sparkling_water` | from the product name | yes |
| `diet` | diet drink | True or False | from the product name | yes |
| `upcs` | number of barcodes merged into the row | count | calculated | no |
| `units` | packs sold; one 24-can pack counts as 1 | packs | raw (`MOVE`) | no, this is a result |
| `litres` | sales volume = units x litres per pack; blank if the size cannot be read | litres | calculated | no, this is a result |
| `revenue` | sales value = price x units | US$ | calculated | no, this is a result |
| `gross_profit` | sales value x margin | US$ | calculated | no, this is a result |
| `margin` | gross profit / sales value, based on average purchase cost | share, 0.25 = 25% | raw (`PROFIT`) | no, this is a result |
| `price` | average price paid per pack | US$ | calculated | planned |
| `deal_code` | promotion code: B = bonus buy, C = coupon, S = price cut, G = not documented; a blank does not mean there was no promotion | B, C, S, G or blank | raw (`SALE`) | planned |
| `regular_price` | highest price of the product in that store in the same quarter | US$ | calculated | **no**, it can include later weeks |
| `discount` | how far `price` is below `regular_price` | share, 0.34 = 34% | calculated | **no**, it uses `regular_price` |
| `discounted` | the row has a promotion code, or `discount` is 5% or more | True or False | calculated | **no**, it uses `discount` |

For the model, `regular_price` and the two columns based on it will be recalculated from past weeks only.

## 2. Raw sales file: `wsdr.csv`

One row is one barcode in one store in one week. 17,730,501 rows.

| Column | Meaning |
|---|---|
| `STORE` | store number |
| `UPC` | barcode |
| `WEEK` | week number |
| `MOVE` | units sold |
| `QTY` | bundle size, for example 3 for "3 for $2" |
| `PRICE` | price of the bundle, US$ |
| `SALE` | promotion code |
| `PROFIT` | gross margin in percent, based on average acquisition cost |
| `OK` | 0 = marked as suspect, 1 = not marked |

Sales value = `PRICE` x `MOVE` / `QTY`

## 3. Raw product file: `upcsdr.csv`

One row is one barcode. 1,746 rows.

| Column | Meaning |
|---|---|
| `COM_CODE` | commodity code; groups are mixed and have no names |
| `UPC` | barcode |
| `DESCRIP` | product name |
| `SIZE` | pack size |
| `CASE` | number of packs in a case |
| `NITEM` | item code, which links old and new barcodes of the same product |
