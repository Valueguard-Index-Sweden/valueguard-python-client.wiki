The code below gives an example of how to use the client to get area information field data
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

print(vgClient.area_information_field(search_criteria={
"area_ids":6
}))
```

## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| name | Name of information field | Befolkningsmängd | 
| id | ID of information field | 1 | 

## Search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| area_ids | ID of areas | {1, 2, 3} | 

## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/area/information/field?access_token={access_token}&area_ids={id}
```

## Curl
```
curl --location --request GET 'https://api.valueguard.se/v1/area/information/field?access_token={TOKEN}&area_ids={ID}'
```