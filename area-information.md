The code below gives an example of how to use the client to get area information data
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

print(vgClient.area_information(search_criteria={
"area_id":5
}))
```

## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| area_id | ID of area | 5 | 
| field_id | ID of field | 1 | 
| field_name | Name of the information field | Befolkningsmängd | 
| value | Value of the chosen field | 1407 | 
| unit | Unit of the chosen field | Antal människor | 
| information_source_id | ID of the information source | 1 | 
| information_source_name | Name of the information source | Befolkningsstatistik | 

## Search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| area_ids | ID of areas | {1, 2, 3} | 
| key_ids | ID of keys | {1, 2, 3} | 


## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/area/information?access_token={access_token}&area_ids={area_id}
```