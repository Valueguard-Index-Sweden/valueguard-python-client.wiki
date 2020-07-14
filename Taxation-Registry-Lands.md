## Get taxation lands registry data

The code below gives an example of how you would use the client to fetch data from the taxation lands registry

```Python
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

property_key = "280192344"

print(vgClient.taxation_registry_lands(offset=i, limit=limit, search_criteria={"property_key":property_key}))
```

## Field List

| Field name  | Lantm,namn  | Type | Description |
| ------------- |------------- | ------------- | ------------- |
| property_key* | FNR | varchar(9) |  PROPERTY KEY |
| year* | AR | varchar(4) |  ÅRTAL(Fastighetslängdsår plus 1) Det år uppgifterna skall hållas tillgängliga i fastighetsregistret. Exempel : 2004 hålls 2003 års fastighetslängd tillgänglig. (2003 års fastighetslängd  innehåller fastighetsbeståndet 1 jan. 2003). |
| id_taxation_unit* | ID-TAXENHET* | varchar(8) |  SSKATTEVERKET'S NATIONAL KEY FOR TAXING UNIT |
| id_valuation_unit* | ID-VE* | bigint(10) |  SSKATTEVERKET'S IDENTITY ON VALUATION UNIT |
| assessed_value_plot | JVARDE  | int(7) |   Tax value in tkr after adjustment.
| adjustment_code_plot  | JUSTKOD  |  varchar(3) |   Code for cause of adjustment on a valuation unit
| no_identical_val_units   | VEANTLIK  | int(5)  |   The number of merged valuation units with identical content.
| plot_area  | AREALTMT | int(7)  |   Area information for plots of land in sqm
| subdivision_type | FASTFOR | varchar(2)  |   Property law conditions on detached house land: <br> 00 = Information missing <br> 01 = Independent <br> 02 = Detachable <br> 03 = Not detachable
| detached_house_type | TYPBEBY | varchar(2)  |   Type of building on detached house land: <br> 00 = Information missing <br> 01 = Detached <br> 02 = Chain house <br> 03 = Townhouse
| water_sewerage_type  | KODVA | varchar(2)  |    Access to water and sewage: <br> 1 = Municipal water all year round <br> 2 = Private water all year round <br> 3 = Municipal / Private summer heritage. <br> 4 = Water is missing <br> Number of sewers: <br> 1 = Municipal sewer <br> 2 = Individual sewer <br> 3 = Drain is missing
| shore_distance_type  | KODBEL | varchar(2)  |   (Location class) The building site's distance from the shoreline <br> 01 = (Beach) not more than 75 m and own beach <br> 02 = (Near the beach) not more than 75 m without own beach <br> 03 = (Near the beach) more than 75 m but not more than 150 m <br> 04 = (Not beach or near the beach) more than 150 m 
| taxation_area  | RIKTVOMR | varchar(7)  |   Value range guide
|  value_before_adjustment  | VARDEFJUST | int(9)  |   Value in tkr before any adjustment
