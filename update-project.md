
## Create or update projects

The code below gives an example of how to use the client to create or update a project.
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

print(vgClient.project_update(search_criteria={
     "id":"a5bb766e-453d-4e85-a92c-f2c51b86c332",
     "name": "Updated Project Name",
     "updated_at": "2024-05-15",
     "search_criteria": {
         "ads_reference": {
             "category": "house",
             "living_area_reference": "100",
             "wgs84lat": "59.123456",
             "wgs84lon": "18.123456"
         },
         "sales_reference": {
             "category": "house",
             "living_area_reference": "150",
             "wgs84lat": "59.654321",
             "wgs84lon": "18.654321"
         },
        "ads_market_share": {
             "category": "house",
             "rt90x_min": "6586700",
             "rt90x_max": "6596700",
             "rt90y_min": "1367905",
             "rt90y_max": "1377905"
         }
      }
}))
```
## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| id | ID of the project | a5bb766e-453d-4e85-a92c-f2c51b86c332 |
| name | Name of the project | Bergslagsresan 155 |
| created_at | Date when the project was created | 2023-11-23 |
| updated_at | Date when the project was updated | 2024-01-01 |
| search_criteria | saved search_criteria | { ads_reference{}, sales_reference{} } |


## Search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| id | ID of the project | a5bb766e-453d-4e85-a92c-f2c51b86c332 |
| name | Name of the project | Bergslagsresan 155 |


## Json body

```json
{
"id": "1fb9ca75-590a-42de-8269-5312b854917b"
"name": "Kantorsgatan 53, Uppsala"
"created_at": "2023-01-23",
"updated_at": "2024-11-23"
"search_criteria":{
  "ads_reference":{
      "category":"apartment",
      "living_area_reference":"78",
      "wgs84lat":"59.864908174031974",
      "wgs84lon":"17.648463519218435"
  }
  "sales_reference":{
      "category":"apartment",
      "living_area_reference":"23",
      "wgs84lat":"55.864908174031974",
      "wgs84lon":"17.648463519218435"
  }
  "ads_market_share":{
      "category":"apartment",
      "rt90x_min":"6586700",
      "rt90x_max":"6596700",
      "rt90y_min":"1367905",
      "rt90y_max":"1377905"
  }
}
```

## Raw request
#### Post/Put (Create/Update)
```bash
curl https://api.valueguard.se/v1/project-update?access_token={access_token}
body: json body
```

