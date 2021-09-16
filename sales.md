## Get sales

The code below gives an example of how to use the client to get sales.
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")


print(vgClient.sales(search_criteria={
    "id":"234234234234"
}))
```

## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| id | sale id | 3242342342 | 
| street | Street name in address | 1:a villagatan | 
| number | Street number in address | 1 | 
| letter | Letter after street number in address, if any | A | 
| rooms | Number of rooms for areas above 7sqm, <br> excluding kitchen and bathroom | 5 | 
| living_area | Area of residence in sqm | 137 | 
| floor | The floor of the residence | 2 | 
| floors | The highest floor on the address | 2 |
| construction_year | Year it was built | 1920 | 
| category | apartment for apartments, house for detached houses, town houses etc.| apartment |
| plot_area | Area of the plot belonging to the residence in sqm | 896 | 
| sold_price | Price the property was sold for | 1900000 | 
| monthly_fee | Monthly fee | 3654 |
| recounted_price | Recounted price to current value | 2300000 | 
| index_id | index used to recount price | 292392932323 | 
| contract_date | The day the sales contract was signed for the | 2018-03-12 | 
| error_code | 1 = suspected error in data <br> 0 = no suspected error in data | 0 |
| rt90x | X-coordinate (longitude) from RT90. <br> a Swedish positioning system by LMV used before 2007 | 6586700.0 |  
| rt90y |  Y-coordinate (latitude) from RT90. <br> a Swedish positioning system by LMV used before 2007  | 1367905.0 |


## Search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| category | Category of residence | apartment |
| id | sale id | 123123123123 |


## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/sales?access_token={access_token}&id={id}
```