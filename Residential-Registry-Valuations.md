## Import all valuations

The code below gives an example of how to use the client to fetch all the valuations.
```python
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

mydb = mysql.connector.connect(
   host="<db_host>",
   user="<db_username>",
   passwd="<db_password>",
   database="<db_name>"
)

mycursor = mydb.cursor()
limit = 20000
i = 0
while True:
    data = vgClient.residential_registry_valuations(i, limit)
    for residence in data['residences']:
        residence_id = residence['id']
        for valuation in residence['valuations']:
            sql = "INSERT IGNORE INTO <RESIDENTIAL_REGISTRY_VALUATIONS-TABLE> (`id`,`valuation_date`, `value`, `quality`) " \
                  "VALUES (`%s`,`%s`,`%s`,`%s`)"
            sql_val = (residence_id, valuation['valuation_date'], valuation['value'], valuation['quality'])
            mycursor.execute(sql, sql_val)
            mydb.commit()
            print(sql_val)
    fetched_data = data['meta_data']['offset'] + data['meta_data']['response_rows']
    if data['meta_data']['total_nr_records'] <= data['meta_data']['offset'] + data['meta_data']['response_rows']:
        break
    i += data['meta_data']['response_rows']
```

## Search by id

Example:
```
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")


print (vgClient.residential_registry_valuations(offset=0, limit=1, search_criteria={
    "id":"1144425"
}))
```

## response example 

```json
{
  "meta_data": {
    "total_nr_records": 1,
    "offset": 0,
    "limit": 1,
    "response_rows": 1
  },
  "residences": [
    {
      "id": "1144675",
      "valuations": [
        {
          "value": 1725427,
          "quality": 5,
          "valuation_date": "2019-10-27"
        }
      ]
    }
  ]
}
```

## Quality
| Quality | Description |
| ------------- | ------------- |
| 5 | |
| 4 | |
| 3 | |
| 2 | |
| 1 | |

## Field list

| Field name  | Type | Description |
| ------------- | ------------- | ------------- |
| id | |  The id of the object
| valuation_date | |
| value | |
| quality | |

## Search Criteria fields

| Field name  | Description |
| ------------- | ------------- |
| id | The id of the object | 


## Raw request
### GET

```bash
curl https://api.valueguard.se/v1/residential/registry/valuations?access_token={ACCESS_TOKEN}&offset={OFFSET}&limit={LIMIT}&{SEARCH_CRITERA AS VALUE-KEY PAIR &id="123"...} 
```


