The code below gives an example of how to use the client to get area information tag data
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

print(vgClient.area_information_tag(search_criteria={
"ids":1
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
| ids | IDs of areas | {1, 2, 3} | 

## Raw request
#### Get
```bash
curl https://api-prod.valueguard.se/v1/area/information/tag?access_token={access_token}&ids={id}
```