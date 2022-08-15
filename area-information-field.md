The code below gives an example of how to use the client to get area information field data
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

print(vgClient.area_information_fields(search_criteria={
"name":"Befolkningsmängd"
}))
```

## Search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| name | Name of information field | Befolkningsmängd | 
| id | ID of information field | 1 | 

## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/area/information/field?access_token={access_token}&id={id}
```