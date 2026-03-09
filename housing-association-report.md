# Housing Association Reports

## Get housing association reports

The code below gives an example of how to use the client to get a housing association.
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")


print(vgClient.housing_association_report(
    housing_association_id="1234-56",
    year=2024)
)
```



## Search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| housing_association_id | Organization number of the housing association | 769640-7803 | 
| year | Year of the report | 2024 |

## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/housing-association/report?housing_association_id={housing_association_id}&year={year}&access_token={access_token}
```