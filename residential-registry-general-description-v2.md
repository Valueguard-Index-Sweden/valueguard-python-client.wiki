* Based on official data from the Swedish Land Registry (_Lantmäteriet_), but managed and improved by Valueguard and available through our easy to use API.
* The residential registry contains more than **5.9 million** homes in Sweden. Homes are classified with the same house type, owner category and tenure (ownership type) definitions as Statistics Sweden (_SCB_).
* We have correctly coded **99.6** percent of all tenancies and **99.9** percent of all cooperative housing.
* The registry is available in two versions side by side during a transition period: **v1** (`residential_registry`, `residential_registry_markup`) and **v2** (`residential_registry_v2`, `residential_registry_markup_v2`). This documentation describes v2. If you are moving from v1, see [Migrating from v1 to v2](migration-v1-to-v2).

* We update the registry every quarter.
* The Residential Registry Markups helps you keep track of changes in the Residential Registry and adds additional information from other sources. Each row contains the ID of a home, new or additional information, the type of change (`change_type`) and the date of the change (`updated_at`).
You can use this either to keep your copy of the registry up to date without downloading the entire dataset or to add additional fields of information coming from other sources than the official Real Estate Registry (Fastighetsregistret).
* Every home has a data quality indicator, `error_code`, with a short explanation in `error_description`. See [Code lists](code-lists-v2#error_code-and-error_description).
* The variable "construction_year" is missing in **4** percent of houses and **22** percent of apartments. It is possible to mark up the build year in around 20 percent of these objects by using swedb_markup (sales and ads).
* The variable "apartment_area" is missing in **1** percent of houses and **0.2** percent of apartments. The rate of missing "apartment_area" is much higher for some less common house types (i.e farms).
* The registry is complete with number of rooms and kitchen type for apartments
* The matching percentage of sold homes to the registry is **94.3** percent for sales within the last 12 months and **97.5** percent for all older sales

> **Notice: legacy fields.** `type_code`, `living_area`, `ancillary_area` and `standard_points` will no longer be updated with new information. See [Known limitations](#known-limitations).

## Markups Logic
The main residential registry table contains a snapshot of what homes exist in Sweden today, and what they are like. This snapshot is updated quarterly. All changes to this table are recorded in the Markups table: a new home is delivered as `INSERT`, a changed home as `UPDATE`, and a removed home as `DELETE`. This means that you can use it to track changes over time and go back and look at what the Swedish housing market looked like X years ago. The Markups table also contains extra information from other sources, such as ads. For example, the build year of a house might be wrong or missing in the Land Registry database but we have recorded an ad saying it is X. We then add that in the Markups table, but not in the main residential registry table since that one contains only public information. Build year is a good example since it is often missing or faulty in the public records, especially for homes built before 1929 or for newly built homes.

See [Residential Registry Markups](residential-registry-markups-v2) for how to use the table.

## Change Rate
The registry is updated quarterly. The number of unique records in the registry grows with an average of circa 0.3 percent each quarter while less than 0.03 percent of he records are deleted. The quarterly net growth rate of the registry is thus around 0.25 percent. About 0.2 percent of the records are updated each quarter. This figure includes records with some change in at least one field and does not include new or deleted records. See the table below.

| | New | Updated | Deleted | 
| ---|---|---|---|
| **Quarterly change rate (in %)**| 0.3 | 0.2 | 0.03 |

## Comparison with SCB
The house type (`house_type`), owner category (`owner_category`) and tenure (`ownership_type`) follow the definitions Statistics Sweden uses for the Swedish housing stock. Compared with SCB's published figures for 2025:

| Tenure (`ownership_type`) | SCB 2025 | Valueguard v2 | Difference |
|---|---|---|---|
| Rented apartment (Hyresrätt) | 2 066 976 | 2 150 184 | +83 208 (+4.0 %) |
| Co-operative apartment (Bostadsrätt) | 1 286 941 | 1 287 501 | +560 (+0.04 %) |
| Property rights (Äganderätt) | 1 936 881 | 2 559 831 | +622 950 (+32 %), see holiday homes below |
| Unknown (Uppgift saknas) | 695 | none | |

| Owner category (`owner_category`) | SCB 2025 | Valueguard v2 |
|---|---|---|
| Municipal housing companies (Allmännyttiga bostadsföretag) | 846 105 | 844 863 |
| Co-operative housing associations (Bostadsrättsföreningar) | 1 281 139 | 1 281 771 |
| Private individuals (Fysiska personer) | 2 058 088 | 2 680 518 |
| Co-operative rental associations (Kooperativa hyresrättsföreningar) | 12 424 | 12 618 |
| State, municipality, region (Stat, kommun, region) | 63 905 | 72 338 |
| Swedish limited companies (Svenska aktiebolag) | 854 329 | 874 372 |
| Unknown (Uppgift saknas) | 695 | 46 787 |
| Other owners (Övriga ägare) | 174 808 | 184 249 |

The figures for private individuals and property rights differ because SCB excludes holiday homes from its statistics (SCB classified 697 702 homes as holiday homes for 2024) while the Valueguard registry includes them. See [Known limitations](#known-limitations).

## Known limitations
* **Holiday homes.** The Valueguard registry estimates them using legacy `TYPKOD = 221` classification, so the number of small houses (`house_type = Småhus`), property rights and private owners is higher than official SCB's estimates, which exclude holiday homes. `vacation_like_home` gives our estimate of which homes are holiday homes.
* **Housing associations (bostadsföreningar)** are counted as `Bostadsrätt` in `ownership_type`, but belong to `Övriga ägare` in `owner_category`, in accordance to SCB classifications.
* **Legacy tax fields.** `type_code`, `living_area`, `ancillary_area` and `standard_points` come from the tax register through v1. They are not updated and are NULL for homes that did not exist before 2025-06-03.
* **Property area (`plot_area`)** is the area of the property unit's polygon. Large property units (forests, farms) give large values.
* **Data quality.** Homes with `error_code` 1–3 have an uncertain or missing link to address, entrance, building or property unit, or a field that has been blocked. See [Code lists](code-lists-v2#error_code-and-error_description).

[//]: # (* **Owner-occupied apartments &#40;ägarlägenheter&#41; are not identified.** `ownership_type = Äganderätt` only occurs for small houses. SCB reports 4 144 owner-occupied apartments in multi-family houses; in the Valueguard registry these are classified as rented &#40;Hyresrätt&#41;.)
[//]: # (* **Co-operative rental associations** are identified from the legal form, name and a list of known organisations. SCB reports slightly fewer organisation numbers with this legal form than the register delivers; the number of homes matches within 2 %.)
[//]: # (* **Unknown owner category.** 46 787 homes have `owner_category = Uppgift saknas` &#40;SCB: 695&#41;: no legal form is known for the owner.)
[//]: # (* **Construction year.** `construction_year` is the construction year of the home in the apartment register and can be missing. `building_year_built` is the year of the building. See [the explanation of 1909 and 1929]&#40;residential-registry-markups#overrepresentation-of-years-1909-and-1929-in-construction_year&#41;.)
