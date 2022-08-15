The code below gives an example of how to use the client to get area category data
```python3
import valueguard
import requests
import pandas

api_host="<api_host>"

vgClient = valueguard.Client()
vgClient.server_url = api_host
vgClient.authenticate("<username>", "<password>")

vgClient.access_token

url = api_host + "/v1/area/category?access_token=" + vgClient.access_token
response = requests.request("GET", url, headers={}, data={})
pandas.DataFrame(response.json()['area_categories'])
```

## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/area/category?access_token={access_token}&id={id}
```