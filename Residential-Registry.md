## Import the whole registry to MySQL-database

The code below gives an example of how to use the client to fetch the whole registry.
```python
import mysql.connector 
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

## Delta-update 
Only download updates since date 
example:
```python
import mysql.connector 
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")
limit = 20000
i = 0

sql = """
REPLACE INTO `<table_name>` 
(`id`, `street`, `number`, `letter`, `apartment_nr`,`rooms`, `home_type`, `ownership_type`,
 `deleted`, `probability_deleted`, `updated_at`, `updated_from`) 
 VALUES (%s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s); 
      """
print(datetime.datetime.now())
while True:
    data = vgClient.residential_registry(offset=i, limit=limit, search_criteria={
        "updated_at_min": "2018-01-01"
    })
    for residence in data['residences']:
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
    print("fetched data: " + str(fetched_data))
    if data['meta_data']['total_nr_records'] <= data['meta_data']['offset'] + data['meta_data']['response_rows']:
        break
    i += data['meta_data']['response_rows']

```

## Search in the registry

Example:
```python
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

limit=5

print (vgClient.residential_registry(offset=0, limit=limit, search_criteria={
    "address":"Vangsbyvägen"
}))

print (vgClient.residential_registry(offset=0, limit=limit, search_criteria={
    "address":"Vangsbyvägen 16"
}))
```

## Field list
> OBS! You will only be able to fetch the fields that you have access to.

| Field name  | Type | Example | Description |
| ------------- | ------------- | ------------- | ------------- |
| id | varchar(255) | 481515 |
| property_key | int(8) | 170053749 |
| address | varchar(60) | 1:a villagatan 1, 65341 |
| street | varchar(60) | 1:a villagatan |
| number | varchar(10) | 1 |
| letter | char(5) | A |
| postal_code | varchar(7) | 65341 |
| postal_area | varchar(40) | Karlstad |
| house_nr | mediumint(5) | 1 |
| apartment_nr | smallint(4) | 1101 |
| living_space | double | 137 |
| apartment_area | smallint(4) | 137 |
| rooms | double | 5 |
| floor | double | 2 |
| floors | double | 2 |
| apartment_category | tinyint(2) | 1 |
| kitchen_type | tinyint(2) | 1 |
| building_purpose | tinyint(2) | 1 |
| sweref99x | int(7) | 6583373 |
| sweref99y | int(7) | 413689 |
| rt90x | double | 6586700 |
| rt90y | double | 1367905 |
| wgs84lat | double | 59.3801951334688 |
| wgs84lon | double | 13.4808053113366 |
| construction_year | smallint(4) | 1920 |
| owner_id  | char(11) | 769613-3375 |
| building_type | tinyint(2) | 33 |
| type_code | smallint(3) | 320 |
| home_type | varchar(20) | lägenhet |
| ownership_type | varchar(30) | bostadsrätt |
| living_area | smallint(5) | 130 |
| ancillary_area | smallint(5) | 40 |
| standard_points | tinyint(2) | 32 |
| plot_area | int(9) | 896 |
| error_code | tinyint(1) | 0 |
| deleted | tinyint(1) | 0 |
| probability_deleted | decimal(3,2) | 0.00 |
| area_id | int(9) | 7850 |
| area_name | varchar(60) | Karlstad_Romstad/Strand |
| updated_at | varchar(10) | 2016-06-19 |
| updated_from | varchar(60) | public_data |

## Search Criteria fields
> OBS! Searching for parameters that you do not have access to will be ignored in the API!

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| id | The id of the object | 481515 |
| address | address with postal code | 1:a villagatan 1, 65341 |
| apartment_area_max | Maximum apartment area | 200 |
| apartment_area_min | Minimum apartment area | 80 |
| apartment_category | Category of apartment | 4 |
| apartment_nr | Appartment number | 901 |
| area_id | Area’s id | 5920 |
| building_purpose | Building purpose | 1 |
| construction_year_max | Maximum construction year | 2000 |
| construction_year_min | Minimum construction year | 1960 |
| floor_max | Maximum floor | 3 |
| floor_min | Minimum floor | 2 |
| floors_max | Maximum number of floors | 8 |
| floors_min | Minimum number of floors | 6 |
| kitchen_type | Kitchen type | 3 |
| living_space_max | Maximum living space | 210 |
| living_space_min | Minimum living space | 85 |
| owner_id | Owner’s id | 782600-0312 |
| postal_area | Postal area | Borlänge |
| postal_code | Postal code | 78436 |
| rooms_max | Maximum number of rooms | 5 |
| rooms_min | Minimum number of rooms | 2 |
| updated_at_min | Minimum update date | 2016-08-10 |

## Raw request
### GET
```bash 
curl https://api.valueguard.se/v1/residential/registry?access_token={ACCESS_TOKEN}&offset={OFFSET}&limit={LIMIT}&{SEARCH_CRITERA AS VALUE-KEY PAIR &address="Vangsbyvägen"...}
```

