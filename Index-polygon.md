## Get index polygon

The code below gives an example of how to use the client to get index polygon.
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")


print(vgClient.index_polygon(search_criteria={
    "id":913011018001046,
}))
```

## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| crs_properties_name | The coordinate system used | EPSG:4326 | 
| properties_area_name | Name of the area | Stockholms testarea | 
| properties_area_id | Id of the area | 529833 | 
| coordinates | coordinates that makes up the polygon | [18.093692, 59.318709],[18.088857,59.319425], [18.088379,59.319496] | 


## Search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| id | Index id | 913011018001046 |

## Raw public index request
#### Get
```bash
curl https://api.valueguard.se/v1/index/polygon?id={id}
```