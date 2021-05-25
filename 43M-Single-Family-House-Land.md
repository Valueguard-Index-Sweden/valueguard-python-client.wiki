## Get data

The code below gives an example of how you would use the client to fetch data from table 43M - Single Family House Land

```Python
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

property_key = "280192344"

i = 0
limit = 10

print(vgClient.taxation_registry_lands(offset=i, limit=limit, search_criteria={"property_key":property_key}))
```

## Field List

| Field name  | Lantm,namn  | Type | Description |
| ------------- |------------- | ------------- | ------------- |
| property_key* | FNR | varchar(9) |  Property key |
| year* | AR | varchar(4) | The year the information in this table is to be available in the registry  |
| id_taxation_unit* | ID-TAXENHET* | varchar(8) | The Swedish Tax Agency's id key for a taxation unit |
| id_valuation_unit* | ID-VE* | bigint(10) | The Swedish Tax Agency's id key for a valuation unit |
| assessed_value_plot | JVARDE  | int(7) |   Tax value in tkr after adjustment.
| adjustment_code_plot  | JUSTKOD  |  varchar(3) | Code for cause of adjustment on a valuation unit
| no_identical_val_units   | VEANTLIK  | int(5)  | The number of merged valuation units with identical content.
| plot_area  | AREALTMT | int(7)  |   Area for plots of land in sqm
| subdivision_type | FASTFOR | varchar(2)  | Property law conditions on land: <br> 00 = Information missing <br> 01 = Independent <br> 02 = Detachable <br> 03 = Not detachable |
| detached_house_type | TYPBEBY | varchar(2) | Type of building on land: <br> 00 = Information missing <br> 01 = Fully detached <br> 02 = Chain house <br> 03 = Townhouse |
| water_sewerage_type  | KODVA | varchar(2)  |    Access to water and sewage <br> First number, water: <br> 1 = Municipal water all year round <br> 2 = Private water all year round <br> 3 = Municipal OR Private water in summer only <br> 4 = Water is missing <br> Second number, sewage: <br> 1 = Municipal sewage <br> 2 = Individual sewage <br> 3 = Sewage missing
| shore_distance_type  | KODBEL | varchar(2)  | Distance from the shoreline of any buildings <br> 01 = (Beach) not more than 75 m and own beach <br> 02 = (Near the beach) not more than 75 m without own beach <br> 03 = (Near the beach) more than 75 m but not more than 150 m <br> 04 = (Not beach or near the beach) more than 150 m |
| taxation_area  | RIKTVOMR | varchar(7)  | Region for valuation |
| value_before_adjustment  | VARDEFJUST | int(9)| Value in tkr before any adjustment |

## Search Criteria fields

| Field name  | Description |
| ------------- | ------------- |
| property_key | Property key | 
| valuation_unit_id | Valuation unit id |

## Raw request
```bash
curl https://api.valueguard.se/v1/taxation/registry/lands?access_token={ACCESS_TOKEN}&offset={OFFSET}&limit={LIMIT}&{SEARCH_CRITERA AS VALUE-KEY PAIR &property_key="123"...} 