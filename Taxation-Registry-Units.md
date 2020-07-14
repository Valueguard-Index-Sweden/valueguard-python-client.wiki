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

