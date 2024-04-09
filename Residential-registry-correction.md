# Sending in corrections 
Example:
```python
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")


print (vgClient.residential_registry_correction(from={"address":"Vangsbyvägen 13A"},
                                                to={
                                                       "address":"Vangsbyvägen 13"
                                                }))

```

## Field list


| Field name  | Type | Example | Description |
| ------------- | ------------- | ------------- | ------------- |
| id | varchar(255) | 481515 | unique id (serial number) for all residences <br> source: Valueguard
| property_key | int(8) | 170053749 | unique id for all properties <br> source: Fastighetsregistret LMV
| address | varchar(60) | 1:a villagatan 1, 65341 | address of the residence (street, nr, letter, postal code, postal area) <br> source: Fastighetsregistret LMV
| street | varchar(60) | 1:a villagatan | street name in address
| number | list | [1,3,None] | number of the street in address
| letter | char(5) | A | letter of the street in address
| entrance | varchar(5) | U1 | entance of the address, empty string (i.e. "") if not specified
| is_meter_address | tinyint(1) | 1 | 1 = the address is a meter address (i.e. the number of the address is of type "302-12") <br> 0 = the address is not a meter address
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
| sweref99x | int(7) | 6583373 | X-coordinate (latitude) from SWEREF. <br> a Swedish positioning system by LMV used from 2007 (note: according to usual standard for sweref-coordinates, the X-coordinate should denote longitude but we have chosen to use the previous standard from the rt90 system in which the x-coordinate denotes latitude)
| sweref99y | int(7) | 413689 | Y-coordinate (longitude) from SWEREF. <br> a Swedish positioning system by LMV used from 2007 (note: see the note for sweref99x)
| rt90x | double | 6586700 | X-coordinate (latitude) from RT90. <br> a Swedish positioning system by LMV used before 2007
| rt90y | double | 1367905 | Y-coordinate (longitude) from RT90. <br> a Swedish positioning system by LMV used before 2007
| wgs84lat | double | 59.3801951334688 | Y-coordinate (latitude) from WGS84. <br> a global positioning system
| wgs84lon | double | 13.4808053113366 | X-coordinate (longitude) from WGS84. <br> a global positioning system
| construction_year | smallint(4) | 1920 | building year <br> The construction_year = 1909 for houses and 1929 for flats/apartments are in some cases used by Lantmäteriet when the true year of construction is unknown. For more info see [detailed explanation](/Valueguard-Index-Sweden/valueguard-python-client/wiki/Residential-Registry-Markups#Overrepresentation-of-years-1909-and-1929-in-construction_year)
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



## Raw request
### GET
```bash 
curl https://api.valueguard.se/v1/residential/registry/correction?access_token={ACCESS_TOKEN}&offset={OFFSET}&limit={LIMIT}&{SEARCH_CRITERA AS VALUE-KEY PAIR &address="Vangsbyvägen"...}
```


