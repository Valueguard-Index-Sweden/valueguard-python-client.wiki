## Get taxation units registry data

The code below gives an example of how you would use the client to fetch data from the taxation units registry

```python
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

residential_registry_id = "1152016"
property_key = "280192344"
property_uuid = "0a565cd4-06e7-1dcf-e053-9443ed8fe5c8"

print(vgClient.taxation_registry_units(offset=i, limit=limit, search_criteria={"residential_registry_id":residential_registry_id}))
print(vgClient.taxation_registry_units(offset=i, limit=limit, search_criteria={"property_key":property_key}))
print(vgClient.taxation_registry_units(offset=i, limit=limit, search_criteria={"property_uuid":property_uuid}))
```
## Field list

| Field name  | Lantm,namn  | Type | Description |
| ------------- |------------- | ------------- | ------------- | 
| residential_registry_id  | -  | int(8)    | Unique id (serial number) for all residences. Source: Valueguard. NOTE: Only for 1:1 matches between taxation- and residential registries
| property_key  | FNR*  | int(8)    | FASTIGHETSNYCKEL
| county_id  | LANKOD  | int(7)  | LÄNSKOD <br> Enligt SCBs regionala indeln.
| municipality_id  | KOMKOD  | int(7)  | KOMMUNKOD <br> Enligt SCBs regionala indeln
| property_unit_designation_municipality | KOMMUN  | varchar(16)  | KOMMUN/REGISTEROMRÅDE
| property_unit_designation_district | TRAKT  | varchar(40)  | TRAKT <br> Motsvarar i regel bynamnet på landsbygden och stadsdels- eller kvartersnamn inom tätort
| property_unit_designation_block | BLOCK  | varchar(4)  | BLOCK <br> Innehåller ett blocknummer för Fastigheter förutom när trakt är ett kvartersnamn då block innehåller en asterisk (*), Innehåller S för Samfällighet, FS för Fiskesamfällighet och GA för Gemensamhetsanläggning. 
| property_unit_designation_sign  | TKN  | varchar(1)    | TECKEN, ”:” eller blankt
| property_unit_designation_unit | ENHET  | varchar(4)   | ENHET <br> Lägsta nivå i fastighetsbeteckningen. Specifikt för varje reg.enhet inom resp. block
| condominium  | AGARLAG  | varchar(1) |  Registerenheten är en ägarlägenhetfastighet (J/N) 
| property_uuid  | UUID  | varchar(36)  | UNIVERSAL UNIK IDENTITET 
