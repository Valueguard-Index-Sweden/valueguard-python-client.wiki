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

Codes for the fields with a code list (marked **code list**) are described in [Code lists](code-lists-v2).

| Field name  | Type | Example | Description |
| ------------- | ------------- | ------------- | ------------- |
| id | varchar(255) | 481515 | unique id (serial number) for all residences <br> source: Valueguard
| uuid | varchar(36) | 909aa424-01f4-21ec-e040-edfa12d2c3f1 | unique UUID of the residence <br> source: Lantmäteriet
| record_updated_at | timestamp | 2026-06-19 | date when this record was last changed in Valueguard's registry
| updated_at | timestamp | 2026-06-19 | date for delivery from Lantmäteriet
| address_uuid | varchar | 909aa424-01f4-21ec-e040-edfa12d2c3f2 | UUID of the address <br> source: Lantmäteriet
| entrance_uuid | varchar | 909aa424-01f4-21ec-e040-edfa12d2c3f3 | UUID of the entrance <br> source: Lantmäteriet
| building_uuid | varchar | 909aa424-01f4-21ec-e040-edfa12d2c3f4 | UUID of the building <br> source: Lantmäteriet
| property_uuid | varchar | 909aa424-01f4-21ec-e040-edfa12d2c3f5 | UUID of the property <br> source: Lantmäteriet
| owner_id | varchar | 769613-3375 | organizational number, for example of a housing cooperative
| owner_type | varchar | | the type of the registered owner
| owner_category | varchar | | the category of the registered owner
| owner_name | varchar | Brf Exemplet | name of the registered owner
| apartment_nr | smallint | 1101 | unique number on every apartment at the same address
| apartment_area | smallint | 137 | area of residence in sqm (all home types) <br> source: Lägenhetsregistret LMV
| rooms | double | 5 | number of rooms for areas above 7 sqm, excluding kitchen and bathroom (not available for houses)
| kitchen_type | smallint | 1 | 1 = kitchen <br> 2 = kitchenette <br> 3 = kitchen cabinet <br> 4 = no kitchen equipment <br> 9 = unknown
| apartment_category | smallint | 1 | 1 = ordinary apartment <br> 2 = special apartment customized for elderly or disabled <br> 3 = student residence <br> 4 = other special residence <br> 9 = missing
| construction_year | smallint | 1920 | building year <br> The construction_year = 1909 for houses and 1929 for flats/apartments are in some cases used by Lantmäteriet when the true year of construction is unknown. For more info see [detailed explanation](/Valueguard-Index-Sweden/valueguard-python-client/wiki/Residential-Registry-Markups#Overrepresentation-of-years-1909-and-1929-in-construction_year)
| floor | double | 2 | the floor of the residence
| floors | double | 2 | the highest floor on the address
| below_grade_stories_total | double | 1 | number of stories below grade (basement levels) in the building
| floor_number | smallint | 2 | floor number of the residence
| home_type | varchar | lägenhet | the different types of residence are divided into: <br> radhus (townhouse) <br> lägenhet (apartment) <br> kedjehus (terraced house) <br> villa (house) <br> lantbruk (farm) <br> småhus övriga (other houses) <br> lantbruk övriga (other farms) <br> okänd (unknown)
| house_type | varchar | | the type of house
| ownership_type | varchar | bostadsrätt | the different types of ownership are divided into: <br> äganderätt (property rights) <br> bostadsrätt (co-operative apartment) <br> hyresrätt (rented apartment) <br> tomträtt (site leasehold) <br> okänd (unknown), vast majority rentals
| entrance_type | smallint | 1 | type code of the entrance
| county_code | varchar | 05 | County code
| municipality_code | varchar | 0513 | Municipality code
| municipality_name | varchar | Karlstad | Municipality name
| address | varchar | 1:a villagatan 1, 65341 | address of the residence (street, nr, letter, postal code, postal area) <br> source: Fastighetsregistret LMV
| property_unit_designation | varchar | TEST TESTSKOG 1:12 | The property unit designation (fastighetsbeteckning)
| property_key | varchar | 170053749 | unique id for all properties <br> source: Fastighetsregistret LMV
| type_code | smallint | 320 | 113 = farm unit (building value < 50000 SEK) <br> 120 = farm unit (built-up) <br> 213 = house (building value < 50000 SEK) <br> 220 = house (built-up) <br> 221* = house (cottege) <br> 222* = house (3 or more residence buildnings) <br> 320 = rental (residences) <br> 321 = rental (residences & local places) <br> 325 = rental (local places) <br> 823 = special unit. <br> * = type code ended in 2015 but is in the register. These are the codes for number of residences of 10000 or more. Complete list can be found at the Swedish Tax Agency.
| vacation_like_home | smallint | 1 | 1 = Estimated to be a vacation home <br> 0 = Estimated to not be a vacation home
| apartment_yn | smallint | 1 | 1 = the residence is an apartment <br> 0 = the residence is not an apartment
| house_yn | smallint | 0 | 1 = the residence is a house <br> 0 = the residence is not a house
| land_lease_yn | smallint | 0 | 1 = the property is held with site leasehold (tomträtt) <br> 0 = it is not
| residence_per_building | int | 24 | number of residences in the building
| address_type | smallint | 1 | type code of the address
| number | varchar | 1 | number of the street in address
| letter | varchar | A | letter of the street in address
| entrance | varchar | U1 | entrance of the address, empty string (i.e. "") if not specified
| address_deviation | varchar | UH1 | deviation designation of the address (avvikelsebeteckning)
| postal_code | varchar | 65341 | postal code
| postal_area | varchar | Karlstad | postal area
| street | varchar | 1:a villagatan | street name in address
| farm_name | varchar | | farm name (gårdsnamn) part of the address, where applicable
| sweref99x | int | 6583373 | X-coordinate (latitude) from SWEREF. <br> a Swedish positioning system by LMV used from 2007 (note: according to usual standard for sweref-coordinates, the X-coordinate should denote longitude but we have chosen to use the previous standard from the rt90 system in which the x-coordinate denotes latitude)
| sweref99y | int | 413689 | Y-coordinate (longitude) from SWEREF. <br> a Swedish positioning system by LMV used from 2007 (note: see the note for sweref99x)
| rt90x | double | 6586700 | X-coordinate (latitude) from RT90. <br> a Swedish positioning system by LMV used before 2007
| rt90y | double | 1367905 | Y-coordinate (longitude) from RT90. <br> a Swedish positioning system by LMV used before 2007
| wgs84lat | double | 59.3801951334688 | Y-coordinate (latitude) from WGS84. <br> a global positioning system
| wgs84lon | double | 13.4808053113366 | X-coordinate (longitude) from WGS84. <br> a global positioning system
| county_or_parish | varchar | TEST | county/parish part of the property unit designation
| area_id | int | 7850 | id for area_name
| area_name | varchar | Karlstad_Romstad/Strand | Valueguard's own neighbourhood definitions
| house_nr | int | 1 | unique number on every house belonging to the same property
| building_purpose | smallint | 1 | 1 = home <br> 2 = industry <br> 3 = society <br> 4 = organization <br> 5 = business building <br> 6 = complement buildning <br> 7 = other buildning
| building_type | smallint | 33 | -1 = missing <br> 1 = bathhouse <br> 2 = fire station <br> 3 = bus station <br> 4 = distribution building <br> 5 = veterinary <br> 6 = army <br> 7 = health care center <br> 8 = university <br> 9 = ice rink <br> 10 = railway station <br> 11 = municipality building <br> 12 = correctional institution <br> 13 = cultural building <br> 14 = police station <br> 15 = treatment plant <br> 16 = riding area <br> 17 = community <br> 18 = hospital <br> 19 = school <br> 20 = sports area <br> 21 = university <br> 22 = water treatment plant <br> 24 = multi arena <br> 30 = detached house <br> 31 = terraced house <br> 32 = townhouse <br> 33 = block of apartments <br> 35 = house with several apartments <br> 40 = other production industry <br> 41 = gas turbine facility <br> 42 = hotel for industries <br> 43 = chemical industry <br> 44 = condensing plant <br> 45 = nuclear plant <br> 46 = food industry <br> 47 = metal- or machine industry <br> 48 = textile industry <br> 49 = wood industry <br> 50 = hydroelectric plant <br> 51 = windmills <br> 52 = heating plant <br> 53 = other industry building <br> 99 = unspecified
| building_year_built | smallint | 1972 | year the building was built
| year_built_effective | smallint | 1998 | effective year built of the building, adjusted for major renovations
| building_on_non_owned_land | smallint | 0 | 1 = the building stands on land not owned by the building owner (byggnad på ofri grund) <br> 0 = it does not
| tax_tract | varchar | TESTSKOG | tract (trakt) part of the property unit designation
| tax_block | varchar | 1 | block part of the property unit designation
| tax_lot | varchar | 12 | lot (enhet) part of the property unit designation
| plot_area | bigint | 896 | area of the plot belonging to the residence in sqm
| error_code | smallint | 0 | 1 = suspected error in data <br> 0 = no suspected error in data
| error_description | varchar | | description of the suspected error, where error_code = 1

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
