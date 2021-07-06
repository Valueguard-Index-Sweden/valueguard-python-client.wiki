## Index normalized
The code below gives an example of how to use the client to get index data
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")


print(vgClient.index_normalized(search_criteria={
    "id":110001800403
}))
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
            "average_date": "2006-01-15",
            "value": 122
        },
        {
            "average_date": "2005-12-15",
            "value": 117
        },
        {
            "average_date": "2005-11-15",
            "value": 119
        },
        {
            "average_date": "2005-10-15",
            "value": 118
        },
        {
            "average_date": "2005-09-15",
            "value": 115
        },
        {
            "average_date": "2005-08-15",
            "value": 114
        },
        {
            "average_date": "2005-07-15",
            "value": 107
        },
        {
            "average_date": "2005-06-15",
            "value": 105
        },
        {
            "average_date": "2005-05-15",
            "value": 106
        },
        {
            "average_date": "2005-04-15",
            "value": 105
        },
        {
            "average_date": "2005-03-15",
            "value": 103
        },
        {
            "average_date": "2005-02-15",
            "value": 102
        },
        {
            "average_date": "2005-01-15",
            "value": 100
        }
    ]
}
```

## Required search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| id | Index id | 110001800403 |

## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/index/normalized?access_token={access_token}&id={id}
```