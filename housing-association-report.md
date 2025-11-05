# Housing Association Reports

## Get housing association reports

The code below gives an example of how to use the client to get housing association reports.


## Search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| housing_association_id | Organization number of the housing association | 769640-7803 | 
| year | Year of the report | 2024 |

## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/housing-association-reports?housing_association_id={housing_association_id}&year={year}&access_token={access_token}
```