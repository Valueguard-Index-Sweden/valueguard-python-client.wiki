## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| geometry | Coordinates of edges | [wgs84lat, wgs84long], [wgs84lat, wgs84long], ... | 
| area_display_name | Name of area | Vidablick, Norrköping |
| area_id | ID of area | 5987 |
| field_display_name | Name of field | Pris per kvadratmeter - bostadsrätter och småhus, genomsnitt |
| field_id | ID of field | 13 |
| field_unit | Unit of field | SEK |
| field_value | Value of field | 20000 |
| valid_from | Valid from datetime | 2022-06-07T22:00:00.000+0000 |
| valid_to | Valid to datetime | 2022-06-07T22:00:00.000+0000 |

## Search criteria fields 

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| information_field_id | ID of information field | 13 | 
| category_id | ID of category | 2 |


## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/area/map?access_token={access_token}&information_field_id={information_field_id}&category_id={category_id}
```