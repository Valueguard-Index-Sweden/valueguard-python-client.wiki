> This page is temporary. v1 and v2 are delivered side by side for a transition period of a few months. The page is removed when v1 is retired. The end date of v1 is announced separately.

## Overview

| | v1 | v2 |
|---|---|---|
| Registry (snapshot) | `residential_registry` | `residential_registry_v2` |
| Markups (changes) | `residential_registry_markup` | `residential_registry_markup_v2` |
| Best of external | `residential_registry_best` | not available yet |
| Valuations | `residential_registry_valuation` | not available yet, see [Valuations](residential-registry-valuations) |
| Key | `id` | `id` (unchanged) and `uuid` (new) |

* **`id` is the same in v1 and v2.** A home keeps its id. New homes in v2 get new ids; an id is never reused.
* Homes in v1 that have no corresponding home in v2 are delivered as `DELETE` rows in the first delivery of `residential_registry_markup_v2`.
* The two versions can be used at the same time. Fields that exist in both keep their names.

## What you need to do

1. Fetch from the `_v2` tables. Add the new fields you need and remove the removed ones from your mapping.
2. Change how you read deletions: use `change_type = 'DELETE'` instead of `deleted` and `probability_deleted`.
3. Check the fields that have changed content (see [below](#changes-in-field-content)), above all `error_code`, `home_type`, `ownership_type`, `floor`, `municipality_code`, `building_type`, `building_purpose` and `plot_area`.
4. Change the column types: `updated_at` is a timestamp, `number` is text.
5. Fetch the whole of `residential_registry_v2` once, and then fetch changes from `residential_registry_markup_v2` as described in [Markups](residential-registry-markups-v2).

## Fields

### New fields
| Field | Description |
|---|---|
| uuid | the residence's id at Lantmäteriet |
| record_updated_at | when Valueguard detected the change |
| change_type | markups: `BASE`, `INSERT`, `UPDATE`, `DELETE` |
| address_uuid, entrance_uuid, building_uuid | ids at Lantmäteriet for address, entrance and building (property_uuid already existed) |
| owner_type, owner_name, owner_category | the owner's type, name and SCB owner category |
| owner_id_verified | the same value as `owner_id` when it has been seen as the seller on a listing or a sale, otherwise empty |
| land_lease_yn | site leasehold (moved out of `ownership_type`) |
| house_type | SCB's house type |
| below_grade_stories_total, floor_number | floors below the entrance floor and floor number from the lowest floor |
| error_description | explanation of `error_code` |
| farm_name, address_type, address_deviation | address details; `address_type` replaces `is_meter_address` |
| municipality_name | |
| building_year_built, year_built_effective, building_on_non_owned_land, entrance_type | building details |
| tax_tract, tax_block, tax_lot | the parts of the property designation |
| farm_like_home | model estimate of homes on agricultural properties (farm units), the counterpart of `vacation_like_home` |

### Removed fields
| Field | Why | Instead |
|---|---|---|
| deleted | | `change_type = 'DELETE'` in the markups. The registry only has existing homes |
| probability_deleted | no corresponding information in v2 | |
| is_meter_address | | `address_type = 2` |
| person_registered, person_registered_date, first_person_registered_date | no source in v2 | |
| sensitive_data (search criterion) | no source in v2 | |

### Changed data types
| Field | v1 | v2 |
|---|---|---|
| updated_at | varchar(10), date | timestamp (only the date is significant) |
| number | varchar(10) in markups, list in registry | varchar(12), always text |
| apartment_nr | smallint(4) | int2, four digits without leading zeroes |
| apartment_area | smallint(4) | int2 |
| type_code | smallint(3) | int2 |
| building_type, building_purpose | tinyint(2) | int2 |
| sweref99x/y | int(7) | int4 |
| plot_area | int(9) | int8 |
| rooms, floor, floors | double | float8 (same) |

### Markups
| | v1 | v2 |
|---|---|---|
| Deleted homes | `deleted = 1`, `probability_deleted` | `change_type = 'DELETE'` |
| New homes | a row with the home's fields | `change_type = 'INSERT'` |
| `updated_at` | the date of the change at Valueguard | the date the row was published on the API server. Can be later than the change was detected |
| `record_updated_at` | | when the change was detected at Valueguard |
| Selection with `updated_at_min` | latest `updated_at` for `public_data` | latest `updated_at` you have. See [Markups](residential-registry-markups-v2#how-to-use-updated_at-to-get-only-updates) |

## Changes in field content

Fields that have the same name in v1 and v2 but a different content.

### Data quality: error_code and error_description
| | v1 | v2 |
|---|---|---|
| Values | 0 = no suspected error, 1 = suspected error | 0 = ok, 1 = warning, 2 = a field has been blocked, 3 = a link is missing |
| Reasons | two main reasons: differing counts of homes on the same property and coordinates outside Sweden | the link from the home to address, entrance, building and property unit is uncertain, undecided or missing; or a single field is suspected or blocked |
| Explanation | | `error_description`, at most three reasons |

Code `1` in v2 is not the same as `1` in v1. Treat v2's 0 as "use the home", 1 as "use with caution", and 2–3 as "check before use". See [Code lists](code-lists-v2#error_code-and-error_description).

### House type, ownership type and owner
v2 classifies homes the same way SCB does (see [Code lists](code-lists-v2#house_type-text) and [General description](residential-registry-general-description-v2#comparison-with-scb)). A comparison of all 5.98 million homes that exist in both versions shows that most values stay the same, but some move.

**`ownership_type`**
* Each v1 value keeps 97–99 % of its homes in v2: 97 % of v1 `äganderätt` is still `Äganderätt`, 99 % of `bostadsrätt` is still `Bostadsrätt` and 99 % of `hyresrätt` is still `Hyresrätt` (98.6 %).
* v1 `okänd` (651 000 homes, mostly rentals) is now decided: 81 % `Hyresrätt`, 14 % `Äganderätt` and 5 % `Bostadsrätt`. `okänd` no longer occurs.
* v1 `tomträtt` (41 700 homes) is no longer a tenure. 94 % are now `Äganderätt` and the site leasehold is in `land_lease_yn = 1`.
* About 68 000 homes with `äganderätt` in v1 are `Hyresrätt` in v2, because the owner is not a private individual. These include about 36 000 houses.

**`home_type`**
* `Villa`, `Radhus`, `Kedjehus` and `Lägenhet` keep 97–98 % of their homes.
* v1 `lantbruk`, `lantbruk övriga` and `småhus övriga` no longer exist. 98–99 % are now `Villa`.
* v1 `okänd` (282 000 homes) is decided: 51 % `Lägenhet`, 44 % `Villa`.
* New values: `Småhus med flera lägenheter`, `Ospecificerad` and `Övrig`. `Småhus med flera lägenheter` takes about 93 000 homes that v1 called `lägenhet`.
* v2 takes `home_type` from the building type; v1 used the tax code (`type_code`). A home with an apartment number is always `Lägenhet`; about 20 000 houses in v1 are `Lägenhet` for this reason.

**`vacation_like_home`** is calculated with a new model. The values differ from v1 for many homes.

**`owner_id`** is the organisation that lets the homes: the site leaseholder if there is one, otherwise the registered owner. In v1 it was always the registered owner, so for site leaseholds the owner id changes from the landowner to the leaseholder.

**`owner_type`** was the company form of the owner in v1 (from company information). v2 has only `Bostadsrättsförening` and `Bostadsförening`; for other owners it is empty. Use `owner_category` for the type of owner.

### Floors
`floor` and `floors` count differently. In v2 **the entrance floor is 0** (v1: 1) and basements are negative: apartment number 0901 is floor -1 in v2. `floors` is the number of floors at the entrance. `floor_number` (new) numbers the floors from 1 to `floors` and is the field to use if you want a "floor number from the bottom" that is the same for every entrance.

### Address and area
* `address` now contains street, number, letter, postal code **and postal area**: `Storgatan 3A, 65341 Karlstad`. In v1 it had no postal area.
* `municipality_code` is four digits including the county (`0180`). v1 had two digits (`80`).
* `parish_code` is the whole LKF code with six digits (county, municipality and parish). v1 had only the last two digits (the parish).
* `building_purpose` and `building_type` have a code list of their own, see [Code lists](code-lists-v2). Most codes are unchanged for `building_type`. `building_purpose` uses Lantmäteriet's names: 4 = Verksamhet and 5 = Ekonomibyggnad.
* `entrance_type` and `address_type` are new fields with codes. `address_type = 2` replaces `is_meter_address`.
* `plot_area` is calculated from the property unit's polygon in v2 and exists for every home with a property unit. In v1 it was the tax register's area. Values differ for most homes.
* `area_id` and `area_name` are the same fields as in v1.
* Coordinates: the same positioning systems. Most homes have the same point (within 10 m); about 83 500 have another address point in v2.

### Legacy fields
> **Notice: legacy fields.** The fields `type_code`, `living_area`, `ancillary_area` and `standard_points` are legacy fields from the tax register. They will **no longer be updated with new information**. The values were copied once from v1 and stay as they are; homes that are new in v2 have no value (NULL). Do not use them for new homes or to follow changes over time.

### Ids and dates
* `updated_at`: see [Markups](#markups) above.
* `property_key` is zero-padded to nine digits, as in v1.
* `type_code`, `living_area`, `ancillary_area` and `standard_points` are legacy fields from the tax register. They are copied from v1 and not updated; new homes have no value.
* `living_space` has the same value as `apartment_area`.

## Fields that have moved or been replaced

| In v1 | In v2 |
|---|---|
| `deleted` | `change_type = 'DELETE'` |
| `is_meter_address` | `address_type = 2` |
| `ownership_type = tomträtt` | `land_lease_yn = 1` |
