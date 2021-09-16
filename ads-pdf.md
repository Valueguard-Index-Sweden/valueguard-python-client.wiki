## Get ads

The code below gives an example of how to get a pdf snapshot of an ad.
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")
ad_id = "2342324"
adPdf = vgClient.ads_pdf(search_criteria={
    "ad_id":"2342342"
})

with open(ad_id + '.pdf', 'wb') as f:
    f.write(adPdf)


```

## Search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| category | Category of residence | apartment |
| id | sale id | 12312312 |
| residential_registry_id | residential_registry_id | 481515 |



## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/ads_pdf?access_token={access_token}&ad_id={ad_id}
```