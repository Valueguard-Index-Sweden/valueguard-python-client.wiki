The code below gives an example of how to use the client to get area category data
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

print(vgClient.area_categories())
```

## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| id | ID of category | 1 | 
| name | Name of category | municipality |

## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/area/category?access_token={access_token}
```