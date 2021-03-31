## Get sales references
The code below gives an example of how to use the client to make a sold reference search.
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")


print(vgClient.sales_references(search_criteria={
    "category":"apartment",
    "living_area_reference":"78",
    "wgs84lat":"59.864908174031974",
    "wgs84lon":"17.648463519218435"
}))
```

## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| address | address of the residence (street, nr, letter, postal code, postal area) | 1:a villagatan 1, 65341 | 
| rooms | number of rooms for areas above 7sqm, excluding kitchen and bathroom (not available for houses) | 5 | 
| living_space | area of residence in sqm (only for houses) | 137 | 
| floor | the floor of the residence | 2 | 
| floors | the highest floor on the address | 2 |
| construction_year | building year | 1920 | 
| building_type | -1 = missing <br> 1 = bathhouse <br> 2 = fire station <br> 3 = bus station <br> 4 = distribution building <br> 5 = veterinary <br> 6 = army <br> 7 = health care center <br> 8 = university <br> 9 = ice rink <br> 10 = railway station <br> 11 = municipality building <br> 12 = correctional institution <br> 13 = cultural building <br> 14 = police station <br> 15 = treatment plant <br> 16 = riding area <br> 17 = community <br> 18 = hospital <br> 19 = school <br> 20 = sports area <br> 21 = university <br> 22 = water treatment plant <br> 24 = multi arena <br> 30 = detached house <br> 31 = terraced house <br> 32 = townhouse <br> 33 = block of apartments <br> 35 = house with several apartments <br> 40 = other production industry <br> 41 = gas turbine facility <br> 42 = hotel for industries <br> 43 = chemical industry <br> 44 = condensing plant <br> 45 = nuclear plant <br> 46 = food industry <br> 47 = metal- or machine industry <br> 48 = textile industry <br> 49 = wood industry <br> 50 = hydroelectric plant <br> 51 = windmills <br> 52 = heating plant <br> 53 = other industry building <br> 99 = unspecified| 33 | 
| standard_points | a number between 0-59 based on assessed value measuring the condition of the residence, higher number represents better condition (not available for co-operative apartments) | 32 |
| ancillary_area | ancillary area in sqm, not part of the primary building area | 40 | 
| plot_area | area of the plot belonging to the residence in sqm | 896 | 
| sold_price | Price the property was sold for | 1900000 | 
| monthly_fee | Monthly fee | 3654 |
| recounted_price | Recounted price to current value | 2300000 | 
| sale_date | Date of sale | 2018-03-12 | 


## Search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| category | Category of residence | apartment |
| living_area_reference | Area of residence in sqm  | 78 |
| wgs84lat | Y-coordinate (latitude) from WGS84. <br> a global positioning system | 59.864908174031974 |
| wgs84lon | X-coordinate (longitude) from WGS84. <br> a global positioning system | 17.648463519218435 |
| floor_reference | The floor of this particular residence | 3 |
| floors_reference | The highest floor in the building residence | 4 |
| rooms_reference | Number of rooms | 4 |
| side_area_reference | Side area | 21 |
| build_year_reference | Year residence was built | 1976 |
| monthly_fee_reference | Monthly fee | 6000 |

## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/sold/sales/references?access_token={access_token}&category={category}&living_area_reference={floor_area_reference}&wgs84lat={wgs84lat}&wgs84lon={wgs84lon}
```