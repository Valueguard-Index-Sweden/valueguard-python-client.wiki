The code below gives an example of how to use the client to get area information field data
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

print(vgClient.area_information_field(search_criteria={
"ids":17,
"names":"avg_recounted_psqm_n_best_threeroom",
}))
```

## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| id | ID of area information field | 17 | 
| name | Name of information field | avg_recounted_psqm_n_best_threeroom | 
| display_name | Display name of information field | Pris per kvadratmeter - tre rum, genomsnitt | 

## Search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| ids | IDs of area information fields | {16, 17} |
| names | Names of area information fields | avg_recounted_psqm_n_best_threeroom |  

## Raw request
#### Get
```bash
curl https://api-prod.valueguard.se/v1/area/information/field?access_token={access_token}&ids=16,17&names=avg_recounted_psqm_n_best_threeroom
```

## Curl
```
curl --location --request GET 'https://api.valueguard.se/v1/area/information/field?access_token={access_token}&ids=16,17&names=avg_recounted_psqm_n_best_threeroom
```