The code below gives an example of how to use the client to get area information data
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")


print(vgClient.area_information(search_criteria={
"area_ids":5,
'field_ids':'13',
'category_ids':1,
'valid_at':'2024-01-12'
}))
```

## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| id | ID of area information entity | 1 | 
| area_id | ID of area | 5 | 
| field_id | ID of field | 13 | 
| field_name | Name of field | avg_recounted_psqm_n_best_total | 
| value | Value of the chosen field | 123456 | 
| unit | Unit of the chosen field | SEK | 
| created_at | Creation datetime | 2022-06-07T22:00:00.000+0000 | 
| updated_at | Update datetime | 2022-06-07T22:00:00.000+0000 | 
| valid_from | Valid from datetime | 2022-06-07T22:00:00.000+0000 | 
| valid_to | Valid to datetime | 2022-06-07T22:00:00.000+0000 | 
| source_id | Id of the information source | 1 | 

## Search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| area_ids | ID of areas | {1, 2, 3} | 
| field_ids | ID of fields | {13, 14} | 
| category_ids | ID of category | {1, 2} |
| valid_at | Filter objects within timeframe between valid_from and valid_to | 2023-09-01 |
| limit | Max number of objects returned | 10000 |


## Raw request
#### Get
```bash
curl https://api-prod.valueguard.se/v1/area/information?access_token={access_token}&area_ids={area_ids}&category_ids={category_ids}&valid_at={YYYY-MM-DD}&field_ids={field_ids}
```

## Curl
```
curl --location --request GET 'https://api-prod.valueguard.se/v1/area/information?access_token={access_token}&area_ids={area_ids}&category_ids={category_ids}&valid_at={YYYY-MM-DD}&field_ids={field_ids}'
```