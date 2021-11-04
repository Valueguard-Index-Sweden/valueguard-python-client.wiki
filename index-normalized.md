The code below gives an example of how to use the client to get index data
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

print(vgClient.index_normalized(search_criteria={
    "id":110001800403
}))
```

To get a public index
```python3

import valueguard
vgClient = valueguard.Client()
print(vgClient.index_normalized(search_criteria={
    "id":701012009000044
}, public=True))
```

## Raw response

```javascript
{
    "id": 110001800403,
    "full_name": "HOX Flats Stockholm",
    "short_name": "Stockholm BR",
    "full_description": "Indexet visar värdeutvecklingen per månad för en genomsnittlig bostadsrätt i Stockholms kommun. Läs mer på http://www.valueguard.se/beskrivning.",
    "short_description": "HOX Index per månad för bostadsrätter i Stockholm (HOXFLATSTO)",
    "version": "4.0.3",
    "quality_id": "5",
    "area_id": "180",
    "house_type": "Bostadsrätter",
    "averaging_period": "1m",
    "ticker": "HOXFLATSTO",
    "averaging_period_nr": "1",
    "rooms": null,
    "year": null,
    "last_publishing_date": "2006-02-11 09:00:00.0",
    "max_i_average_date": "2006-01-15",
    "values": [
         {
            "average_date": "2005-06-15",
            "value": 105.17
        },
        {
            "average_date": "2005-05-15",
            "value": 106.13
        },
        {
            "average_date": "2005-04-15",
            "value": 105.0
        },
        {
            "average_date": "2005-03-15",
            "value": 103.75
        },
        {
            "average_date": "2005-02-15",
            "value": 102.04
        },
        {
            "average_date": "2005-01-15",
            "value": 100.0
        }
    ]
}
```

## Required search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| id | Index id | 110001800403 |


## Optional search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| reference_date | Reference date | 2017-12-24 | 
| reference_value | Reference value | 1500000 | 

## Public index
| Index id  | Index name | 
| ------------- | ------------- |
| 110001800403 | HOX Flats Stockholm |
| 110012800403 | HOX Flats Malmoe |
| 110014800403 | HOX Flats Gothenburg |
| 110090000421 | HOX Flats Medium Cities Sweden |
| 110099990421 | HOX Flats Sweden|
| 701012009000044 | HOX Houses Sweden |
| 701012009999044 | HOX Houses Medium Cities Sweden |
| 201012007191044 | HOX Malmö Villa |
| 201012007211044 | HOX Göteborg Villa |
| 701012007011044 | HOX Stockholm Villa |
| 701019009000044 | HOX Sverige |


## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/index/normalized?access_token={access_token}&id={id}
```

## Raw public index request
#### Get
```bash
curl https://api.valueguard.se/v1/index/normalized/public?&id={id}
```