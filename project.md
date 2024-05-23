## Get project

The code below gives an example of how to use the client to get a project.
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

print(vgClient.project(search_criteria={
    "id":"1fb9ca75-590a-42de-8269-5312b854917b",
}))
```

## Example project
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
#### Get
```bash
curl https://api.valueguard.se/v1/project?access_token={access_token}&id=1fb9ca75-590a-42de-8269-5312b854917b
```