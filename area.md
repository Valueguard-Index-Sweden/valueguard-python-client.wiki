The code below gives an example of how to use the client to get area data
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

print(vgClient.area(search_criteria={
"name":"Huddinge"
}))

```

## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| name | Name of area | Huddinge | 
| id | ID of area | 6 | 
| key | Key of area | 0126 | 
| category | Category of area | 1 | 

## Search criteria fields
| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| ids | ID of areas | {1,2,3} | 
| category_ids | ID of categories | {1,2,3} | 
| min_wgs84lat | lowest allowed latitude | 59.6674 |
| max_wgs84lat | highest allowed latitue | 60.5521 |
| min_wgs84lon | lowest allowed longitude | 15.4121 |
| max_wgs84lon | highest allowed longitude | 16.4212 |

## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/area?access_token={access_token}&ids={id}
```