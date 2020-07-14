## Get taxation lands registry data

The code below gives an example of how you would use the client to fetch data from the taxation lands registry

```Python
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

property_key = "280192344"

print(vgClient.taxation_registry_lands(offset=i, limit=limit, search_criteria={"property_key":property_key}))
```