## Geocode search for coordinates

The code retrieves a list of results for the query

```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")


print(vgClient.geocode(search_criteria={"query":"Uppsala"}))
```

## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| name | The complete name of the search result  | UPPSALA KÅGARBOL 1:3 |
| wgs84_lat | Latitude coordinate in the WGS84 format | 59.82456923826135 |
| wgs84_lon | Longitude coordinate in the WGS84 format | 	18.0641791324908 |



## Search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- |
| query | The search string to retrieve coordinates |  Uppsala |
| limit | The maximum number of search results to return |  10 |

## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/geocode?access_token={access_token}&query={query}
```