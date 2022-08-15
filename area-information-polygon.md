The code below gives an example of how to use the client to get area information polygon data
```python3
import valueguard
import requests
import pandas

api_host="<api_host>"

vgClient = valueguard.Client()
vgClient.server_url = api_host
vgClient.authenticate("<username>", "<password>")

vgClient.access_token

url = api_host + "/v1/area/polygon?access_token=" + vgClient.access_token +"<search criteria>"
response = requests.request("GET", url, headers={}, data={})
response.json()['area_polygons']
```

## Required search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| area_ids | List of area IDs | 1, 2, 3 | 

## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/area/polygon?access_token={access_token}&id={id}
```