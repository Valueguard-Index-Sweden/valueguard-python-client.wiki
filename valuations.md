## Make an valuation 
The code below gives an example of how to use the client to make a valuations.
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")


print(vgClient.valuation(search_criteria={
    "category":"apartment",
    "floor_area_reference":"78",
    "wgs84lat":"59.864908174031974",
    "wgs84lon":"17.648463519218435"
}))
```

## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| price | | 1342234|
| quality | | 2 |
| time | | 2021-01-15 15:11:54 |

### Quality

| Name  | Description |
| ------------- | ------------- |
| 1 | |
| 2 | |
| 3 | |
| 4 | |
| 5 | |

## Required search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| category | | apartment |
| floor_area_reference | | 78 |
| wgs84lat | Y-coordinate (latitude) from WGS84. <br> a global positioning system | 59.864908174031974 |
| wgs84lon | X-coordinate (longitude) from WGS84. <br> a global positioning system | 17.648463519218435 |

## Optional search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| floor_reference | | 3 |
| lot_size_reference | | 52 |
| nr_rooms_reference | | 4 |
| side_area_reference | | 21 |
| nr_floors_reference | | 4 |
| build_year_reference | | 1976 |
| monthly_fee_reference | | 6000 |
| standard_summa_reference | | |

### Category

| Name  | Description |
| ------------- | ------------- |
| house | |
| apartment | |

## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/valuation?access_token={access_token}&category={category}&floor_area_reference={floor_area_reference}&wgs84lat={wgs84lat}&wgs84lon={wgs84lon}
```