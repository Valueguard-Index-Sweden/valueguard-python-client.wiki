The code below gives an example of how to use the client to get area category data
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

print(vgClient.area_category(search_criteria={
"area_ids":5
}))
```

## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| ids | IDs of category | 2 | 
| name | Name of category | delomraden_sverige |

## Search criteria

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| ids | IDs of category | {1, 2} | 
| name | Name of category | delomraden_sverige |

## Raw request
#### Get
```bash
curl https://api-prod.valueguard.se/v1/area/category?access_token={access_token}&ids=1,2&name=delomraden_sverige
```