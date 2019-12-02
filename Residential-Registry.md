## Import the whole registry to MySQL-database

The code below gives an example of how to use the client to fetch the whole registry.
```python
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

## Delta-update 
Only download updates since date 
example:
```
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

TODO
```

## Search in the registry

Example:
```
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

| Field name  | Type | Description |
| ------------- | ------------- | ------------- |
| id | |
| property_key | |
| address | |
| street | |
| number | |
| letter | |
| postal_code | |
| postal_area | |
| house_nr | |
| apartment_nr | |
| living_space | |
| apartment_area | |
| rooms | |
| floor | |
| floors | |
| apartment_category | |
| kitchen_type | |
| building_purpose | |
| sweref99x | |
| sweref99y | |
| rt90x | |
| rt90y | |
| wgs84lat | |
| wgs84lon | |
| construction_year | |
| owner_id  | |
| building_type | |
| type_code | |
| home_type | |
| ownership_type | |
| living_area | |
| ancillary_area | |
| standard_points | |
| plot_area | |
| tenant_ownership | |
| error_code | |
| deleted | |
| probability_deleted | |
| area_id | |
| area_name | |
| updated_at | |
| updated_from | |

## Search Criteria fields
> OBS! Searching for parameters that you do not have access to will be ignored in the API!

| Field name  | Description |
| ------------- | ------------- |
| id | The id of the object | 
| address | address with postal code | 
| apartment_area_max | Maximum apartment area | 
| apartment_area_min | Minimum apartment area | 
| apartment_category | Category of apartment | 
| apartment_nr | Appartment number | 
| area_id | Area’s id | 
| building_purpose | Building purpose | 
| construction_year_max | Maximum construction year | 
| construction_year_min | Minimum construction year | 
| floor_max | Maximum floor | 
| floor_min | Minimum floor | 
| floors_max | Maximum number of floors | 
| floors_min | Minimum number of floors | 
| kitchen_type | Kitchen type | 
| living_space_max | Maximum living space | 
| living_space_min | Minimum living space | 
| owner_id | Owner’s id | 
| postal_area | Postal area | 
| postal_code | Postal code | 
| rooms_max | Maximum number of rooms | 
| rooms_min | Minimum number of rooms | 
| updated_at_min | Minimum update date | 

## Raw request
### GET
```bash 
curl https://api.valueguard.se/v1/residential/registry?access_token={ACCESS_TOKEN}&offset={OFFSET}&limit={LIMIT}&{SEARCH_CRITERA AS VALUE-KEY PAIR &address="Vangsbyvägen"...}
```

