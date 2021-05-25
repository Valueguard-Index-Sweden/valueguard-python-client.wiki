## Get registry units data

The code below gives an example of how you would use the client to fetch data from the registry

```python
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

residential_registry_id = "1152016"
property_key = "280192344"
property_uuid = "0a565cd4-06e7-1dcf-e053-9443ed8fe5c8"

i = 0
limit = 10

print(vgClient.taxation_registry_units(offset=i, limit=limit, search_criteria={"residential_registry_id":residential_registry_id}))
print(vgClient.taxation_registry_units(offset=i, limit=limit, search_criteria={"property_key":property_key}))
print(vgClient.taxation_registry_units(offset=i, limit=limit, search_criteria={"property_uuid":property_uuid}))
```
## Field list

| Field name  | Lantm,namn  | Type | Description |
| ------------- |------------- | ------------- | ------------- | 
| residential_registry_id  | -  | varchar(255)    | Unique id (serial number) for all residences. Source: Valueguard. NOTE: Only for 1:1 matches between taxation- and residential registries
| property_key  | FNR*  | int(8)    | Property key
| county_id  | LANKOD  | int(7)  | County key <br> According to Statistics Sweden's regional division.
| municipality_id  | KOMKOD  | int(7)  | Municipality key <br> According to Statistics Sweden's regional division
| property_unit_designation_municipality | KOMMUN  | varchar(16)  | Municipality
| property_unit_designation_district | TRAKT  | varchar(40)  | Region <br> Usually corresponds to the village name in the countryside and district or neighborhood names in urban areas
| property_unit_designation_block | BLOCK  | varchar(4)  | Block <br> Contains a block number for properties except when the neighborhood is a neighborhood name as the block contains an asterisk (*), Contains S for Samfällighet, FS for Fiskesamfällighet and GA for Gemensamhetsanläggning. 
| property_unit_designation_sign  | TKN  | varchar(1)    | SIGNS, ":" or blank
| property_unit_designation_unit | ENHET  | varchar(4)   | UNIT <br> Lowest level in the property designation. Specific for each unit within each block
| condominium  | AGARLAG  | varchar(1) | The register unit is a piece of property that is owner-occupied apartment (Y / N)
| property_uuid  | UUID  | varchar(36)  | UNIVERSAL UNIQUE IDENTITY


## Search Criteria fields

| Field name  | Description |
| ------------- | ------------- |
| residential_registry_id | Residential registry id | 
| property_key | Property key | 
| property_uuid | Property UUID |

## Raw request
```bash
curl https://api.valueguard.se/v1/taxation/registry/units?access_token={ACCESS_TOKEN}&offset={OFFSET}&limit={LIMIT}&{SEARCH_CRITERA AS VALUE-KEY PAIR &property_key="123"...} 
```
