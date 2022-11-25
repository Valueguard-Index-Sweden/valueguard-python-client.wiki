## Test Account

We have a free test account that you may use to access our api.  
If you want to use it please send an e-mail to info@valueguard.se

## Import the whole registry to MySQL-database

The code below gives an example of how to use the client to fetch the whole registry.
```python
import mysql.connector 
import valueguard

vgClient = valueguard.Client()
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
    data = vgClient.residential_registry(offset=i, limit=limit)
    for residence in data['residences']:
        sql = "INSERT INTO `<table_name>` (`id`, `street`, " \
              "`number`, `letter`, `apartment_nr`,`rooms`, `home_type`, `ownership_type`, `deleted`," \
              "`probability_deleted`, `updated_at`, `updated_from`) VALUES (%s, %s, %s, %s, %s, %s, %s, %s, %s, %s, " \
              "%s, %s); "
        val = (residence['id'],
               residence['street'],
               residence['number'],
               residence['letter'],
               residence['apartment_nr'],
               residence['rooms'],
               residence['home_type'],
               residence['ownership_type'],
               residence['deleted'],
               residence['probability_deleted'],
               residence['updated_at'],
               residence['updated_from'])

        mycursor.execute(sql, val)
        mydb.commit()
    fetched_data = data['meta_data']['offset'] + data['meta_data']['response_rows']
    if data['meta_data']['total_nr_records'] <= data['meta_data']['offset'] + data['meta_data']['response_rows']:
        break
    i += data['meta_data']['response_rows']
```

## Search in the registry

Example:
```python
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

limit=5

print (vgClient.residential_registry(offset=0, limit=limit, search_criteria={
    "address":"Vangsbyvägen"
}))

print (vgClient.residential_registry(offset=0, limit=limit, search_criteria={
    "address":"Vangsbyvägen 16"
}))
```

## Field list
> OBS! You will only be able to fetch the fields that you have access to.

| Field name  | Type | Example | Description |
| ------------- | ------------- | ------------- | ------------- |
| id | varchar(255) | 481515 | unique id (serial number) for all residences <br> source: Valueguard
| property_key | int(8) | 170053749 | unique id for all properties <br> source: Fastighetsregistret LMV
| address | varchar(60) | 1:a villagatan 1, 65341 | address of the residence (street, nr, letter, postal code, postal area) <br> source: Fastighetsregistret LMV
| street | varchar(60) | 1:a villagatan | street name in address
| number | varchar(10) | 1 | number of the street in address
| letter | char(5) | A | letter of the street in address
| postal_code | varchar(7) | 65341 | postal code
| postal_area | varchar(40) | Karlstad | postal area
| house_nr | mediumint(5) | 1 | unique number on every house belonging to the same property
| apartment_nr | smallint(4) | 1101 | unique number on every apartment at the same address
| living_space | double | 137 | area of residence in sqm <br> source: Lägenhetsregistret washed with Fastighetsregistret LMV
| apartment_area | smallint(4) | 137 | area of residence in sqm (all home types)<br> source: Lägenhetsregistret LMV
| rooms | double | 5 | number of rooms for areas above 7sqm, excluding kitchen and bathroom (not available for houses)
| floor | double | 2 | the floor of the residence
| floors | double | 2 | the highest floor on the address
| apartment_category | tinyint(2) | 1 | 1 = ordinary apartment <br> 2 = special apartment customized for elderly or disabled <br> 3 = student residence <br> 4 = other special residence <br> 9 = missing 
| kitchen_type | tinyint(2) | 1 | 1 = kitchen <br> 2 = kitchenette <br> 3 = kitchen cabinet <br> 4 = no kitchen equipment <br> 9 = unknown
| building_purpose | tinyint(2) | 1 | 1 = home <br> 2 = industry <br> 3 = society <br> 4 = organization <br> 5 = business building <br> 6 = complement buildning <br> 7 = other buildning
| sweref99x | int(7) | 6583373 | X-coordinate (longitude) from SWEREF. <br> a Swedish positioning system by LMV used from 2007
| sweref99y | int(7) | 413689 | Y-coordinate (latitude) from SWEREF. <br> a Swedish positioning system by LMV used from 2007
| rt90x | double | 6586700 | X-coordinate (longitude) from RT90. <br> a Swedish positioning system by LMV used before 2007
| rt90y | double | 1367905 | Y-coordinate (latitude) from RT90. <br> a Swedish positioning system by LMV used before 2007
| wgs84lat | double | 59.3801951334688 | Y-coordinate (latitude) from WGS84. <br> a global positioning system
| wgs84lon | double | 13.4808053113366 | X-coordinate (longitude) from WGS84. <br> a global positioning system
| construction_year | smallint(4) | 1920 | building year <br> -1 and missing are different error codes. See [detailed explanation](/Valueguard-Index-Sweden/valueguard-python-client/wiki/Residential-Registry#explanation-for-error-codes-in-construction_year)
| owner_id  | char(11) | 769613-3375 | organizational number, for example of a housing cooperative
| building_type | tinyint(2) | 33 | -1 = missing <br> 1 = bathhouse <br> 2 = fire station <br> 3 = bus station <br> 4 = distribution building <br> 5 = veterinary <br> 6 = army <br> 7 = health care center <br> 8 = university <br> 9 = ice rink <br> 10 = railway station <br> 11 = municipality building <br> 12 = correctional institution <br> 13 = cultural building <br> 14 = police station <br> 15 = treatment plant <br> 16 = riding area <br> 17 = community <br> 18 = hospital <br> 19 = school <br> 20 = sports area <br> 21 = university <br> 22 = water treatment plant <br> 24 = multi arena <br> 30 = detached house <br> 31 = terraced house <br> 32 = townhouse <br> 33 = block of apartments <br> 35 = house with several apartments <br> 40 = other production industry <br> 41 = gas turbine facility <br> 42 = hotel for industries <br> 43 = chemical industry <br> 44 = condensing plant <br> 45 = nuclear plant <br> 46 = food industry <br> 47 = metal- or machine industry <br> 48 = textile industry <br> 49 = wood industry <br> 50 = hydroelectric plant <br> 51 = windmills <br> 52 = heating plant <br> 53 = other industry building <br> 99 = unspecified
| type_code | smallint(3) | 320 | 113 = farm unit (building value < 50000 SEK) <br> 120 = farm unit (built-up) <br> 213 = house (building value < 50000 SEK) <br> 220 = house (built-up) <br> 221* = house (cottege) <br> 222* = house (3 or more residence buildnings) <br> 320 = rental (residences) <br> 321 = rental (residences & local places) <br> 325 = rental (local places) <br> 823 = special unit. <br> * = type code ended in 2015 but is in the register. These are the codes for number of residences of 10000 or more. Complete list can be found at the Swedish Tax Agency.
| home_type | varchar(20) | lägenhet | the different types of residence are divided into: <br> radhus (townhouse) <br> lägenhet (apartment) <br> kedjehus (terraced house) <br> villa (house) <br> lantbruk (farm) <br> småhus övriga (other houses) <br> lantbruk övriga (other farms) <br> okänd (unknown)
| ownership_type | varchar(30) | bostadsrätt | the different types of ownership are divided into: <br> äganderätt (property rights) <br> bostadsrätt (co-operative apartment) <br> hyresrätt (rented apartment) <br> tomträtt (site leasehold) <br> okänd (unknown), vast majority rentals
| living_area | smallint(5) | 130 | area of residence in sqm <br> source: Fastighetsregistret LMV
| ancillary_area | smallint(5) | 40 | ancillary area in sqm, not part of the primary building area
| standard_points | tinyint(2) | 32 | a number between 0-59 based on assessed value measuring the condition of the residence, higher number represents better condition (not available for co-operative apartments)
| plot_area | int(9) | 896 | area of the plot belonging to the residence in sqm
| error_code | tinyint(1) | 0 | 1 = suspected error in data <br> 0 = no suspected error in data <br> [Variable explanation](https://github.com/Valueguard-Index-Sweden/valueguard-python-client/wiki/Residential-Registry-Markups#explanation-for-deleted-and-error_code)
| deleted | tinyint(1) | 0 | 0 = not deleted <br> 1 = deleted <br> 2 = maybe deleted  <br> **OBS! This registry only contains objects with deleted 0 or 2.** <br> For deleted objects, see [markups](/Valueguard-Index-Sweden/valueguard-python-client/wiki/residential-registry-markups) <br> [Variable explanation](https://github.com/Valueguard-Index-Sweden/valueguard-python-client/wiki/Residential-Registry-Markups#explanation-for-deleted-and-error_code)
| probability_deleted | decimal(3,2) | 0.00 | sometimes we know 3/4 out of a group of homes are deleted, but we do not know which 3. Then all get 0.75 here
| area_id | int(9) | 7850 | id for area_name
| area_name | varchar(60) | Karlstad_Romstad/Strand | Valueguard's own neighbourhood definitions
| updated_at | varchar(10) | 2016-06-19 | latest date of update from the sources. <br>  ads: ad date <br> commercial_site: update date with bank-id <br> private_user: date for register in system <br> **public_data: date for delivery from LM** <br> sales: contract date
| updated_from | varchar(60) | public_data | designates the source of an update <br> **OBS! Only public_data in this registry!** <br> For other sources, see [markups](/Valueguard-Index-Sweden/valueguard-python-client/wiki/residential-registry-markups).
| county_code | varchar(2)  | 05 | County code
| municipality_code | varchar(2) | 13 | Municipality code
| parish_code | varchar(2)  | 02 | Parish code
| vacation_like_home | tinyiny(1)  | 1 | 3 = Estimated to be a vacation home <br> 2 = Estimated to be a vaction home but there is someone registered at the address <br> 1 = Estimated to not be a vacation home but no one is registered at the address <br> 0 = Estimated to not be a vacation home
| person_registered | tinyiny(1)  | 0 |  1 = Someone is registered at the address <br> 0 = No one is registered at the address, or we have not been able to match the address.
| person_registered_date |  varchar(10) | 2016-06-19 | Update date for person_registered. Objects that never have had someone registered will have the date of our first information of person_registerd(2020-11-16)
| first_person_registered_date | varchar(10) | 2019-03-12 | The date when the first person currently living there was registered


## Search Criteria fields
> OBS! Searching for parameters that you do not have access to will be ignored in the API!

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| id | The id of the object | 481515 |
| address | address with postal code <br> **NOTE this is treated as a "like", <br> so 'Torgatan' will return both Torgatan and Storgatan** | 1:a villagatan 1, 65341 |
| apartment_area_max | Maximum apartment area | 200 |
| apartment_area_min | Minimum apartment area | 80 |
| apartment_category | Category of apartment | 4 |
| apartment_nr | Appartment number | 901 |
| area_id | Area’s id | 5920 |
| building_purpose | Building purpose | 1 |
| construction_year_max | Maximum construction year | 2000 |
| construction_year_min | Minimum construction year | 1960 |
| floor_max | Maximum floor | 3 |
| floor_min | Minimum floor | 2 |
| floors_max | Maximum number of floors | 8 |
| floors_min | Minimum number of floors | 6 |
| kitchen_type | Kitchen type | 3 |
| living_space_max | Maximum living space | 210 |
| living_space_min | Minimum living space | 85 |
| owner_id | Owner’s id | 782600-0312 |
| postal_area | Postal area | Borlänge |
| postal_code | Postal code | 78436 |
| rooms_max | Maximum number of rooms | 5 |
| rooms_min | Minimum number of rooms | 2 |
| updated_at_min | Minimum update date | 2016-08-10 |
| street | Street name | villagatan |
| letter | House's address letter | A |
| number | House's address number | 34 |
| property_key | Property's unique id | 170053749 |
| ownership_type | Type of ownership | bostadsrätt |
| building_type | Type of building | 21 |
| county_code | County code | 05 |
| municipality_code | Municipality code | 13 |
| parish_code | Type of building | 02 |

## Special search criteria fields
> Requires special access. 

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| SSN | Send in social security number and get the home where he/she is registered | 202005302399 |
| sensitive_data| Signals that a home might be sensitive, for GDPR reasons <br> 0 = Exclude sensitive data, and get only non-sensitive data <br> 1 = Get only sensitive data <br> For all data, just skip this parameter  | 0 |

## Explanation for error codes in construction_year
* construction_year = -1 stands for missing build year in the Residential Registry. However construction_year = 1909 for houses and 1929 for flats/apartments also get recoded to -1 at our end. Se detailed explanation below.

The cause of the "missingness problem" is probably this:
A new Real Property Register (fastighetsregister) was created in 1910 which most likely is the cause to why in reality older buildings have a registered build year of 1909 (i.e. many buildings built prior to 1909 have a false build year of 1909 in the register).
This is why we at our end recode build years equal to 1909 to -1 (missing) - because we can not know if the build year is true or not.
In the register there are also build years older than 1909 and these may be due to owners having corrected the information about their properties in the register.

Above applies for houses but flats/apartments have the corresponding issue with build year 1929 due to different but similar reasons.
 
* An other reason to missingness is that even newer buildings may lack a build year in the register. This is most likely caused by the taxation register, from which the build year is collected for newer buildings, being updated every third year. This in combination with that we on our end only update our Residential Registry (bostadsregistret) with changes to the apartment information and not changes on the information about the buildings. Thus if the taxation register lacks a build year when we first receave the information about new apartments, we are not able to retrieve the information at a later point in time when the taxation register is updated with the information about the build year.

## Raw request
### GET
```bash 
curl https://api.valueguard.se/v1/residential/registry?access_token={ACCESS_TOKEN}&offset={OFFSET}&limit={LIMIT}&{SEARCH_CRITERA AS VALUE-KEY PAIR &address="Vangsbyvägen"...}
```

## Normal use case in Jupyter notebook
* [Residential_registry (Full download)](https://github.com/Valueguard-Index-Sweden/valueguard-jupyter-notebooks/blob/main/notebooks/valueguard-residential-registry-full.ipynb)



