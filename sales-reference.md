## Get sales reference

The code below gives an example of how to use the client to get sales references.
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")


print(vgClient.sales_reference(search_criteria={
    "category":"apartment",
    "living_area_reference":"78",
    "wgs84lat":"59.864908174031974",
    "wgs84lon":"17.648463519218435"
}))
```

## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| street | Street name in address | 1:a villagatan | 
| number | Street number in address | 1 | 
| letter | Letter after street number in address, if any | A | 
| rooms | Number of rooms for areas above 7sqm, <br> excluding kitchen and bathroom | 5 | 
| living_area | Area of residence in sqm | 137 | 
| floor | The floor of the residence | 2 | 
| floors | The highest floor on the address | 2 |
| construction_year | Year it was built | 1920 | 
| category | apartment for apartments, house for detached houses, town houses etc.| apartment |
| home_type | TODO | TODO |
| ancillary_area | Ancillary area in sqm, not part of the primary building area | 40 | 
| plot_area | Area of the plot belonging to the residence in sqm | 896 | 
| sold_price | Price the property was sold for | 1900000 | 
| monthly_fee | Monthly fee | 3654 |
| recounted_price | Recounted price to current value | 2300000 | 
| contract_date | The day the sales contract was signed for the | 2018-03-12 | 


## Search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| category | Category of residence | apartment |
| living_area_reference | Area of residence in sqm  | 78 |
| wgs84lat | Y-coordinate (latitude) from WGS84. <br> a global positioning system | 59.864908174031974 |
| wgs84lon | X-coordinate (longitude) from WGS84. <br> a global positioning system | 17.648463519218435 |
| floor_reference | The floor of this particular residence | 3 |
| floors_reference | The highest floor on the address | 4 |
| rooms_reference | Number of rooms | 4 |
| ancillary_area_reference | Ancillary area in sqm, not part of the primary building area| 21 |
| construction_year_reference | Year it was built| 1976 |
| monthly_fee_reference | Monthly fee | 6000 |

## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/sales/reference?access_token={access_token}&category={category}&living_area_reference={floor_area_reference}&wgs84lat={wgs84lat}&wgs84lon={wgs84lon}
```