The code below gives an example of how to use the client to get area information tag data
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

print(vgClient.area_information_tags(search_criteria={
"name":"Befolkningsstatistik"
}))
```

## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| name | Name of the information tag | Befolkningsstatistik | 
| id | ID of the information tag | 2 | 
| product | Is it a product? | False | 

## Search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| area_ids | ID of areas | {1, 2, 3} | 

## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/area/information/tag?access_token={access_token}&area_ids={id}
```