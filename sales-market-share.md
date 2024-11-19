## Get market share of brokers in percentage

The code below gives an example of how to use the client to get the market percentage of brokers involved in active sales for the area.
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.server_url = "https://api-prod.valueguard.se"
vgClient.authenticate("<username>", "<password>")

print(vgClient.sales_market_share(search_criteria=search_criteria={
  "home_type": [
    "apartment"
  ],
  "ownership_type": [
    "co_operative_apartment"
  ],
  "area_ids": [
    531243
  ]
}))
```
## Response

```json

{
  "sales_market_shares": [
    {
      "firm": "your firm",
      "market_share": 30.0,
      "number_of_sales": 300
    },
    {
      "firm": "other",
      "market_share": 70.0,
      "number_of_sales": 700
    }
  ],
  "transactions_per_broker": [
    {
      "email": "Erik@broker.se",
      "number_of_sales": 50
    },
    {
      "email": "unknown",
      "number_of_sales": 650
    }
  ],
  "number_of_sales": 1000
}

```



### Firm list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| firm | Firm | (Your firm / Others) |
| market_share | Percentage of total sales in the area | 30 |
| number_of_sales | Number of sales for this firm | 50 |

### Broker list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| email | email | Erik@broker.se |
| number_of_sales | Number of sales for that broker | 50 |

### Summary

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| total_sales | Total number of sales combined for all firms | 200 |

## Search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| home_type | List of type of residence | [apartment, house, farm, plot, terraced_house, townhouse] |
| ownership_type | List of type of ownership of residence | [co_operative_apartment, lease, property_rights, site_leasehold, unknown] |
| rooms_min | Minimum number of rooms| 3 | 
| rooms_max | Maximum number of rooms| 5 | 
| living_area_min | Minimum area of residence in sqm | 117 | 
| living_area_max | Maximum area of residence in sqm | 137 | 
| construction_year_min | Earliest allowed construction year of the property | 1920 | 
| construction_year_max | Latest allowed construction year of the property | 1950 | 
| ancillary_area_min | Minimum ancillary area in sqm, not part of the primary building area | 21 |
| ancillary_area_max | Maximum ancillary area in sqm, not part of the primary building area | 25 |
| recounted_price_min | Minimum recounted price | 1700000 | 
| recounted_price_max | Maximum recounted price | 2100000 |
| monthly_fee_min | Minimum monthly fee | 3554 |
| monthly_fee_max | Maximum monthly fee | 3954 |
| contract_date_min | The earliest permitted contract date | 2012-03-23 |
| contract_date_max | The latest permitted contract date | 2012-04-23 |
| rt90x_min | X-coordinate (longitude) from RT90. <br> a Swedish positioning system by LMV used before 2007 | 6586700 |
| rt90y_min | Y-coordinate (latitude) from RT90. <br> a Swedish positioning system by LMV used before 2007  | 1367905 |
| rt90x_max | X-coordinate (longitude) from RT90. <br> a Swedish positioning system by LMV used before 2007 | 6596700 |  
| rt90y_max | Y-coordinate (latitude) from RT90. <br> a Swedish positioning system by LMV used before 2007  | 1377905 |
| rt90y_max | Y-coordinate (latitude) from RT90. <br> a Swedish positioning system by LMV used before 2007  | 1377905 |
| polygons | GeoJSON format for the search region  | [View Example](#GeoJson) |
| area_ids | Area ID to the polygons in the Area endpoint |[540542,540543,540544] | 

### GeoJson
Here is a simple example of a GeoJSON format that can be used for filtering.
#### Polygon
```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [17.5288, 59.7500],
            [17.8094, 59.7500],
            [17.8094, 60.0000],
            [17.5288, 60.0000],
            [17.5288, 59.7500]
          ]
        ]
      },
      "properties": {}
    }
  ]
}
```

## Raw request
#### POST
```bash
curl --location 'https://api.valueguard.se/v1/sales/market-share?access_token=<ACCESS_TOKEN>' \
--data '{"rt90x_min":78,"home_type": [ "apartment"],  "ownership_type": [ "co_operative_apartment"], "rooms_reference":1,"rt90y_min":0}'
```