## Update the residential registry data
The code below gives an example of how would you use the client to fetch all markups.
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

```

```
## Import all markups from date

The code below gives an example of how would you use the client to fetch all markups.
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


```

## Search in markups

Example:
```
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

limit=1

print (vgClient.residential_registry(offset=0, limit=limit, search_criteria={
    "id":"324312"
}))
```

## Field list
> OBS! You will only get update with fields that you have access to.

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
| Field name  | Description |
| ------------- | ------------- |
| id | The id of the object | 
| updated_at_max | Maximum update date | 
| updated_at_min | Minimum update date | 

## Raw request
```
curl https://api.valueguard.se/v1/residential/registry/markups?access_token={ACCESS_TOKEN}&offset={OFFSET}&limit={LIMIT}&{SEARCH_CRITERA AS VALUE-KEY PAIR &id="22133"...}
```

