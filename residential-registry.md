
# Import the whole registry

The code below gives an example of how would you use the client to fetch all the rows.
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
    data = vgClient.residential_registry(offset=i, limit=limit)
    for residence in data['residences']:
        sql = "INSERT INTO `<table_name>` (`id`, `street`, " \
              "`number`, `letter`, `apartment_nr`,`rooms`, `home_type`, `ownership_type`, `deleted`," \
              "`probability_deleted`, `updated_at`, `updated_from`) VALUES (%s, %s, %s, %s, %s, %s, %s, %s, %s, %s, " \
              "%s, %s); "
        val = (residence['id'],
               residence['street'],
               residence['number'],
               residence['letter'],
               residence['apartment_nr'],
               residence['rooms'],
               residence['home_type'],
               residence['ownership_type'],
               residence['deleted'],
               residence['probability_deleted'],
               residence['updated_at'],
               residence['updated_from'])

        mycursor.execute(sql, val)
        mydb.commit()
    fetched_data = data['meta_data']['offset'] + data['meta_data']['response_rows']
    if data['meta_data']['total_nr_records'] <= data['meta_data']['offset'] + data['meta_data']['response_rows']:
        break
    i += data['meta_data']['response_rows']
```

# Search in the registry

Example:
```
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

print (vgClient.residential_registry(offset=0, limit=limit, search_criteria={
    "address":"Vägen"
}))
```
> OBS! Searching for parameteres that you do not have access to will be ignored in the API

# Raw request
### GET
> https://api.valueguard.se/v1/residential/registry?access_token={ACCESS_TOKEN}&offset={OFFSET}&limit={LIMIT}&{SEARCH_CRITERA AS VALUE-KEY PAIR &address="vägen"...}


