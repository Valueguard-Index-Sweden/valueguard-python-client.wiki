## Index recount

The code below gives an example of how to use the client to get an index recounted value
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")


print(vgClient.index_recount(search_criteria={
    "wgs84lat": 59.864908174031974,
    "wgs84lon": 17.648463519218435,
    "home_type": "apartment",
    "reference_date": "2017-12-24",
    "reference_value": 1500000
}))
```

## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| recounted_value | Recounted value  | 2000000 | 
| recounted_date | Date value is recounted to | 2021-03-15 | 


## Required search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| wgs84lat | Y-coordinate (latitude) from WGS84. <br> a global positioning system | 59.864908174031974 |
| wgs84lon | X-coordinate (longitude) from WGS84. <br> a global positioning system | 17.648463519218435 |
| home_type | Category of residence | apartment or house |
| reference_date | Reference date | 2017-12-24 | 
| reference_value | Reference value | 1500000 | 

## Raw request
#### Get
```bash
curl https://api-prod.valueguard.se/v1/index/recount?access_token={access_token}&wgs84lat={wgs84lat}&wgs84lon={wgs84lon}&home_type={home_type}&reference_date={reference_date}&reference_value={reference_value}
```