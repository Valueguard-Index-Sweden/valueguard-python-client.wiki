## Update the residential registry data
The code below gives an example of how you would use the client to fetch all markups.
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

update_at_min = "2018-02-11"

limit = 20000
i = 0
while True:
    data = vgClient.residential_registry_markups(offset=i, limit=limit,
                                                 search_criteria={"updated_at_min": update_at_min})
    for markup_data in data['residences']:
        markup_data_id = markup_data['id']
        del markup_data['id']
        sql_set_part = ""
        val = []
        for field_to_update in markup_data:
            val.append(markup_data[field_to_update])
            if sql_set_part == "":
                sql_set_part = "SET " + field_to_update + " = %s"
            else:
                sql_set_part += ", " + field_to_update + " = %s"
        sql = "UPDATE residential_registry " + sql_set_part + " WHERE id =%s;"
        val.append(markup_data_id)
        mycursor.execute(sql, val)
        mydb.commit()
    if data['meta_data']['total_nr_records'] <= data['meta_data']['offset'] + data['meta_data']['response_rows']:
        break
    i += data['meta_data']['response_rows']

```


## Import all markups from date
The code below gives an example of how would you use the client to fetch all markups.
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

update_at_min = "2018-02-11"


limit = 20000
i = 0
while True:
    data = vgClient.residential_registry_markups(offset=i, limit=limit,
                                                     search_criteria={"updated_at_min": update_at_min})
    for markup_data in data['residences']:
        sql_fields_list = ""
        sql_val_prep = ""
        val = []
        for field_to_update in markup_data:
            val.append(markup_data[field_to_update])
            if sql_fields_list == "":
                sql_fields_list = "(" + field_to_update
                sql_val_prep = "(%s"
            else:
                sql_fields_list += "," + field_to_update
                sql_val_prep += ",%s"
        sql_fields_list += ")"
        sql_val_prep += ")"
        sql = "insert into <database_table> " + sql_fields_list + " VALUES " + sql_val_prep + ";"
        mycursor.execute(sql, val)
        mydb.commit()
    if data['meta_data']['total_nr_records'] <= data['meta_data']['offset'] + data['meta_data']['response_rows']:
        break
    i += data['meta_data']['response_rows']
```

## Search in markups

Example:
```python
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

limit=1

print (vgClient.residential_registry_markups(offset=0, limit=limit, search_criteria={
    "id":"324312"
}))
```

## Field list
> OBS! You will only get update with fields that you have access to.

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
| deleted | tinyint(1) | 0 | 0 = not deleted, 1 = deleted, 2 = maybe deleted (see probablity_deleted)
| probability_deleted | decimal(3,2) | 0.00 | percentage that it no longer exists
| area_id | int(9) | 7850 |
| area_name | varchar(60) | Karlstad_Romstad/Strand |
| updated_at | varchar(10) | 2016-06-19|
| updated_from | varchar(60) | public_data | Designates the source of an update

## Updated_from (data sources)
| name  |  Description |
| ----------- | ---------
 public_data |official update from Lantmäteriet
 private_user | update from someone who manually writes us to inform us of an error (usually resident)
 ads | update originating in a broker ad for this object
sales | update originating in sales data
 hitta.se | update where a user at hitta.se sends in corrections through that website

## How to see if an object is deleted
- The field "deleted" is a boolean that is 1 when a residence no longer exists
- The field "probability_deleted" is the probability that this residence no longer exists when we are unsure. For example, a piece of property which previously had 5 homes may have been rearranged  in a way that 4 of the previous homes no longer exists but we do not know which home still exists. In such a case, all five homes will have 0.80 (4/5 deleted) in this field.

## How to use updated_at to get only updates
We recommend that you set update_at_min to the latest updated_at date you currently have for data where updated_from is 'public_data'. That way you will get all changes since then. Do not put the date when you get a notification from Valueguard that new updates are available since this update may include changes entered between this update and the last one.

## Search Criteria fields
| Field name  |   Example | Description |
| ------------- | ------------- | ------------- |
| id | 1234 |  The id of the object | 
| updated_at_max | 2019-10-01 | Maximum update date | 
| updated_at_min | 1995-03-19 | Minimum update date | 

## Raw request
```
curl https://api.valueguard.se/v1/residential/registry/markups?access_token={ACCESS_TOKEN}&offset={OFFSET}&limit={LIMIT}&{SEARCH_CRITERA AS VALUE-KEY PAIR &id="22133"...}
```

