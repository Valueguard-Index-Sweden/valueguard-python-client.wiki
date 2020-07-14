## Get taxation buildings registry data

The code below gives an example of how you would use the client to fetch data from the taxation buildings registry

```Python
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

property_key = "280192344"
id_valuation_unit = "16398446"

print(vgClient.taxation_registry_buildings(offset=i, limit=limit, search_criteria={"id_valuation_unit":id_valuation_unit}))
print(vgClient.taxation_registry_buildings(offset=i, limit=limit, search_criteria={"property_key":property_key}))

```