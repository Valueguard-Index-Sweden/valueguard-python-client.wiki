## Test Account

We have a free test account that you may use to access our api.
If you want to use it please send an e-mail to info@valueguard.se

This page describes the v2 table `residential_registry_v2`. The v1 table `residential_registry` is described in the v1 documentation. See [Migrating from v1 to v2](migration-v1-to-v2) for the differences.

## Import the whole registry to MySQL-database

The code below gives an example of how to use the client to fetch the whole registry. The registry only contains homes that exist: homes that have been removed are delivered as `DELETE` in the [markups](residential-registry-markups-v2).
```python
import mysql.connector
import valueguard

vgClient = valueguard.Client()
vgClient.server_url = "https://api-prod.valueguard.se"
vgClient.authenticate("<username>", "<password>")

mydb = mysql.connector.connect(
   host="<db_host>",
   user="<db_username>",
   passwd="<db_password>",
   database="<db_name>"
)

mycursor = mydb.cursor()

limit = 20000
i = 0
while True:
    data = vgClient.residential_registry(offset=i, limit=limit, version="v2")
    for residence in data['residences']:
        sql = "INSERT INTO `<table_name>` (`id`, `street`, " \
              "`number`, `letter`, `apartment_nr`, `rooms`, `home_type`, `ownership_type`, " \
              "`updated_at`) VALUES (%s, %s, %s, %s, %s, %s, %s, %s, %s); "
        val = (residence['id'],
               residence['street'],
               residence['number'],
               residence['letter'],
               residence['apartment_nr'],
               residence['rooms'],
               residence['home_type'],
               residence['ownership_type'],
               residence['updated_at'])

        mycursor.execute(sql, val)
        mydb.commit()
    if data['meta_data']['total_nr_records'] <= data['meta_data']['offset'] + data['meta_data']['response_rows']:
        break
    i += data['meta_data']['response_rows']
```

## Search in the registry

Example:
```python
import valueguard

vgClient = valueguard.Client()
vgClient.server_url = "https://api-prod.valueguard.se"
vgClient.authenticate("<username>", "<password>")

limit = 5

print(vgClient.residential_registry(offset=0, limit=limit, version="v2", search_criteria={
    "address": "Vangsbyvägen"
}))

print(vgClient.residential_registry(offset=0, limit=limit, version="v2", search_criteria={
    "address": "Vangsbyvägen 16"
}))
```

## Field list
> OBS! You will only be able to fetch the fields that you have access to.

> **Notice: legacy fields.** The fields `type_code`, `living_area`, `ancillary_area` and `standard_points` are legacy fields from the tax register. They will **no longer be updated with new information**. The values were copied once from v1 and stay as they are; homes that are new in v2 have no value (NULL). Do not use them for new homes or to follow changes over time.

| Field name  | Type | Example | Description |
| ------------- | ------------- | ------------- | ------------- |
| id | varchar(255) | 481515 | unique id (serial number) for all residences, the same id as in v1 <br> source: Valueguard
| uuid | varchar(36) | 3f2b8c1e-6d1a-4c3e-9a55-0c1d2e3f4a5b | the residence's unique id at Lantmäteriet (UUID) <br> source: Lägenhetsregistret LMV
| updated_at | timestamp | 2026-11-05 00:00:00 | the day the row was published on the API server. For the registry: the day of the home's latest change. See [Markups](residential-registry-markups-v2#how-to-use-updated_at-to-get-only-updates)
| record_updated_at | timestamp | 2026-11-03 14:22:10 | when Valueguard detected the latest change of the home. Use this if you download the whole registry and want to see when a home last changed
| address_uuid | varchar(36) | | the address's id at Lantmäteriet (UUID) <br> source: Fastighetsregistret LMV
| entrance_uuid | varchar(36) | | the entrance's id at Lantmäteriet (UUID)
| building_uuid | varchar(36) | | the building's id at Lantmäteriet (UUID). Only set when the entrance has been verified against the address
| property_uuid | varchar(36) | 909aas24-01f4-21ec-e040-edfaasfassd2c3f | the id of the property unit (UUID type)
| property_key | varchar(9) | 170053749 | unique id for all properties, zero-padded to nine digits <br> source: Fastighetsregistret LMV
| property_unit_designation | varchar(255) | TEST TESTSKOG 1:12 | the property unit
| owner_id | varchar(11) | 769613-3375 | organizational number of the owner, for example of a housing cooperative. For site leaseholds (tomträtt) the leaseholder, otherwise the registered owner. Empty for private individuals
| owner_id_verified | varchar(11) | 769613-3375 | the same value as `owner_id` when that organizational number has been seen as the seller on a listing or a sale, so the owner is verified against the market. Empty = not checked
| owner_type | varchar(45) | Bostadsrättsförening | `Bostadsrättsförening` or `Bostadsförening`, otherwise empty
| owner_name | varchar(200) | BRF Exempelgården | name of the owner organisation <br> source: Bolagsverket, otherwise SCB
| owner_category | varchar(40) | Bostadsrättsföreningar | SCB's owner category. See [Code lists](code-lists-v2)
| ownership_type | varchar(30) | Bostadsrätt | tenure, SCB's definition: Bostadsrätt (co-operative apartment), Äganderätt (property rights), Hyresrätt (rented apartment) or Uppgift saknas. Site leaseholds are not a tenure in v2, see `land_lease_yn`. See [Code lists](code-lists-v2)
| land_lease_yn | int2 | 0 | 1 = site leasehold (tomträtt), 0 = not
| apartment_nr | int2 | 1101 | unique number on every apartment at the same address, four digits without leading zeroes (0102 gives 102)
| apartment_area | int2 | 137 | area of residence in sqm (all home types), rounded <br> source: Lägenhetsregistret LMV
| living_space | int2 | 137 | area of residence in sqm, the same value as `apartment_area` (kept for compatibility with v1) <br> source: Lägenhetsregistret LMV
| rooms | float8 | 5 | number of rooms for areas above 7 sqm, excluding kitchen and bathroom (not available for houses)
| kitchen_type | int2 | 1 | See [Code lists](code-lists-v2)
| apartment_category | int2 | 1 | See [Code lists](code-lists-v2)
| construction_year | int2 | 1920 | the residence's building year according to the apartment register. The year of the building is `building_year_built`. The construction_year = 1909 for houses and 1929 for flats/apartments are in some cases used by Lantmäteriet when the true year of construction is unknown. For more info see [detailed explanation](residential-registry-markups-v2#overrepresentation-of-years-1909-and-1929-in-construction_year)
| floor | float8 | 2 | the floor of the residence. **The entrance floor is 0** (in v1 it was 1); basement floors are negative
| floors | float8 | 4 | number of floors at the entrance
| below_grade_stories_total | float8 | 1 | number of floors below the entrance floor
| floor_number | int2 | 3 | the floor numbered 1 to `floors` counted from the lowest floor of the entrance, the top floor is equal to `floors`
| home_type | varchar(32) | Lägenhet | the types of residence: Villa, Radhus, Kedjehus, Lägenhet, Småhus med flera lägenheter, Ospecificerad, Övrig. `Lägenhet` for every residence that has an apartment number. See [Code lists](code-lists-v2)
| house_type | varchar(20) | Flerbostadshus | SCB's house type: Småhus, Flerbostadshus, Specialbostäder, Övriga hus. See [Code lists](code-lists-v2)
| living_area | int2 | 130 | area of residence in sqm according to the tax register. Legacy field: copied once from v1, not updated, empty for new residences <br> source: Fastighetsregistret LMV
| ancillary_area | int2 | 40 | ancillary area in sqm, not part of the primary building area. Legacy field: copied once from v1, not updated, empty for new residences
| standard_points | int2 | 32 | a number between 0-59 based on assessed value measuring the condition of the residence, higher number represents better condition (not available for co-operative apartments). Legacy field: copied once from v1, not updated, empty for new residences
| vacation_like_home | int2 | 0 | 1 = estimated to be a vacation home <br> 0 = estimated to not be a vacation home
| farm_like_home | int2 | 0 | 1 = a home on an agricultural property (farm unit, tax type code 100-199): known from the tax type code (110, 113, 120) or estimated by the model <br> 0 = estimated to not be. Empty until the first model run. **code list**
| type_code | int2 | 320 | legacy field from the tax register: copied once from v1, not updated, empty for new residences. See [Code lists](code-lists-v2)
| residence_per_building | int4 | 12 | number of residences on the same property unit and house number. Empty if either is missing
| error_code | int2 | 0 | data quality of the row, 0 (ok) to 3 (link missing). See [error_code and error_description](code-lists-v2#error_code-and-error_description)
| error_description | varchar(100) | Entrékoppling osäker | the reason for `error_code`, at most three reasons separated by `; `. Empty when `error_code` is 0
| address | varchar(160) | Storgatan 3A, 65341 Karlstad | the whole address: street (and farm name), number, letter, postal code and postal area. In v1 the postal area was not included
| street | varchar(60) | Storgatan | street name in address
| farm_name | varchar(60) | Björkgården | farm name in farm addresses (`address_type` 4), placed between street and number
| number | varchar(12) | 3 | number of the street in address (a text: it is not a list)
| letter | varchar(5) | A | letter of the street in address
| entrance | varchar(10) | U1 | entrance of the address, `U` is "uppgång", `UV` = entrance to the left. Empty if not specified
| address_type | int2 | 1 | type of address. Replaces `is_meter_address`. See [Code lists](code-lists-v2)
| address_deviation | varchar(12) | 12B | designation when the address does not follow the standard (for example `12B` instead of number and letter)
| postal_code | varchar(7) | 65341 | postal code
| postal_area | varchar(40) | Karlstad | postal area
| county_code | varchar(4) | 17 | county code
| municipality_code | varchar(6) | 1780 | municipality code, four digits including the county (v1: two digits)
| municipality_name | varchar(60) | Karlstad | municipality name
| parish_code | varchar(10) | 178001 | county, municipality and parish code (LKF code), six digits. In v1 only the last two digits of the code (the parish)
| area_id | int4 | 7850 | id for area_name
| area_name | varchar(100) | Karlstad_Romstad/Strand | Valueguard's own neighbourhood definitions
| sweref99x | int4 | 6583373 | X-coordinate (latitude) from SWEREF. <br> a Swedish positioning system by LMV used from 2007 (note: according to usual standard for sweref-coordinates, the X-coordinate should denote longitude but we have chosen to use the same convention as v1)
| sweref99y | int4 | 413689 | Y-coordinate (longitude) from SWEREF
| rt90x | float8 | 6586700 | X-coordinate (latitude) from RT90. <br> a Swedish positioning system by LMV used before 2007
| rt90y | float8 | 1367905 | Y-coordinate (longitude) from RT90
| wgs84lat | float8 | 59.3801951334688 | Y-coordinate (latitude) from WGS84. <br> a global positioning system
| wgs84lon | float8 | 13.4808053113366 | X-coordinate (longitude) from WGS84
| house_nr | int4 | 1 | unique number on every house belonging to the same property
| building_purpose | int2 | 1 | the building's purpose (type of development). See [Code lists](code-lists-v2)
| building_type | int2 | 33 | the building's type. See [Code lists](code-lists-v2)
| building_year_built | int2 | 1965 | the building's construction year (the residence's is `construction_year`)
| year_built_effective | int2 | 1998 | year of rebuilding
| building_on_non_owned_land | int2 | 0 | 1 = the building stands on land owned by someone else (ofri grund), 0 = not
| entrance_type | int2 | 1 | the entrance's type. See [Code lists](code-lists-v2)
| tax_tract | varchar(60) | TESTSKOG | the tract in the property designation
| tax_block | varchar(60) | 1 | the block in the property designation
| tax_lot | varchar(20) | 12 | the unit in the property designation
| plot_area | int8 | 896 | area of the property unit in sqm, calculated from the property unit's polygon (in v1 the area according to the tax register)

## Search Criteria fields
> OBS! Searching for parameters that you do not have access to will be ignored in the API!

| Field name  | Description | Example |
| ------------- | ------------- | ------------- |
| id | The id of the object | 481515 |
| address | address with postal code <br> **NOTE this is treated as a "like", <br> so 'Torgatan' will return both Torgatan and Storgatan** | 1:a villagatan 1, 65341 |
| apartment_area_max | Maximum apartment area | 200 |
| apartment_area_min | Minimum apartment area | 80 |
| apartment_category | Category of apartment | 4 |
| apartment_nr | Apartment number | 901 |
| area_id | Area's id | 5920 |
| area_ids | Several area ids (comma separated) | 5920,5921 |
| building_purpose | Building purpose | 1 |
| building_type | Type of building | 21 |
| construction_year_max | Maximum construction year | 2000 |
| construction_year_min | Minimum construction year | 1960 |
| county_code | County code | 05 |
| entrance | Entrance to the residence | U1 |
| floor_max | Maximum floor | 3 |
| floor_min | Minimum floor | 2 |
| floors_max | Maximum number of floors | 8 |
| floors_min | Minimum number of floors | 6 |
| home_type | Type of home | lägenhet |
| kitchen_type | Kitchen type | 3 |
| letter | House's address letter | A |
| municipality_code | Municipality code | 0513 |
| number | House's address number | 34 |
| owner_id | Owner's id | 782600-0312 |
| ownership_type | Type of ownership | bostadsrätt |
| postal_area | Postal area | Borlänge |
| postal_code | Postal code | 78436 |
| property_key | Property's unique id | 170053749 |
| property_unit_designation | The property unit | TEST TESTSKOG 1:12 |
| property_uuid | The id of the property (UUID type) | 909aa424-01f4-21ec-e040-edfa12d2c3f5 |
| residence_per_building | How many residences in the building | 1 |
| residence_per_building_min | Minimum amount of residences in the building | 1 |
| residence_per_building_max | Maximum amount of residences in the building | 10 |
| rooms_max | Maximum number of rooms | 5 |
| rooms_min | Minimum number of rooms | 2 |
| street | Street name | villagatan |
| updated_at_min | Minimum update date | 2016-08-10 |
| min_wgs84lat | Minimum WGS84 latitude (bounding box) | 59.30 |
| max_wgs84lat | Maximum WGS84 latitude (bounding box) | 59.45 |
| min_wgs84lon | Minimum WGS84 longitude (bounding box) | 13.40 |
| max_wgs84lon | Maximum WGS84 longitude (bounding box) | 13.55 |

## Special search criteria fields
> Requires special access.

| Field name  | Description | Example |
| ------------- | ------------- | ------------- |
| SSN | Send in social security number and get the home where he/she is registered | 202005302399 |

## Raw request
### GET
```bash
curl https://api-prod.valueguard.se/v2/residential/registry?access_token={ACCESS_TOKEN}&offset={OFFSET}&limit={LIMIT}&{SEARCH_CRITERA AS VALUE-KEY PAIR &address="Vangsbyvägen"...}
```
