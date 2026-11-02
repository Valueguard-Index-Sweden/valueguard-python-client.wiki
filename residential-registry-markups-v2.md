For an explanation of the Markups logic, please see [General Description](https://github.com/Valueguard-Index-Sweden/valueguard-python-client/wiki/residential-registry-general-description)

## Update the residential registry data
The code below gives an example of how you would use the client to fetch all markups and apply them to your local copy of the version 2 registry.
```python
import mysql.connector
import valueguard

vgClient = valueguard.Client()
vgClient.server_url = "https://api-prod.valueguard.se"
vgClient.authenticate("<username>", "<password>")

mydb = mysql.connector.connect(
   host="<db_host>",
   user="<db_username>",
   passwd="<db_password>",
   database="<db_name>"
)

mycursor = mydb.cursor()

update_at_min = "2026-02-11"

limit = 20000
i = 0
while True:
    data = vgClient.residential_registry_markups(offset=i, limit=limit, version="v2",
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
        sql = "UPDATE residential_registry_v2 " + sql_set_part + " WHERE id =%s;"
        val.append(markup_data_id)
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
vgClient.server_url = "https://api-prod.valueguard.se"
vgClient.authenticate("<username>", "<password>")

limit = 1

print(vgClient.residential_registry_markups(offset=0, limit=limit, version="v2", search_criteria={
    "id": "324312"
}))
```

## Field list
> OBS! You will only get updates with fields that you have access to.

All fields of the [Residential Registry V2 field list](https://github.com/Valueguard-Index-Sweden/valueguard-python-client/wiki/Residential-Registry-V2#field-list) can occur in a markup, plus the markup-specific fields below.

| Field name  | Type | Example | Description |
| ------------- | ------------- | ------------- | ------------- |
| updated_from | varchar(60) | public_data | designates the source of an update. [List of sources](#updated_from) |
| updated_at | timestamp | 2026-06-19 | latest date of update from the sources. <br> ads: ad date <br> commercial_site: update date with bank-id <br> private_user: date for register in system <br> public_data: date for delivery from LM <br> sales: contract date |
| grade | smallint | 1 | From 1 to 3, where 1 is the most reliable |
| change_type | varchar(6) | | the type of change the markup represents |

## Updated_from
| name  |  Description |
| ----------- | --------- |
| public_data | official update from Lantmäteriet |
| private_user | update from someone who manually writes us to inform us of an error (usually resident) |
| ads | update originating in a broker ad for this object |
| sales | update originating in sales data |
| commercial_site | update where a user at some commercial site sends in corrections through that website |
| valueguard_internal | Updates of internal variables, for example vacation_like_home |

## How to use updated_at to get only updates
We recommend that you set updated_at_min to the latest updated_at date you currently have for data where updated_from is 'public_data'. That way you will get all changes since then. Do not put the date when you get a notification from Valueguard that new updates are available since this update may include changes entered between this update and the last one.

## How to interpret NULL
When you get NULL for a field in this table, that means that it has changed from its previous state to NULL. It does NOT mean that there is no new value for this field.

## Search Criteria fields
| Field name  |   Example | Description |
| ------------- | ------------- | ------------- |
| id | 1234 |  The id of the object |
| entrance | U1 | Entrance to the residence |
| grade | 1 | Markup grade, from 1 to 3 |
| updated_at_max | 2026-10-01 | Maximum update date |
| updated_at_min | 2026-03-19 | Minimum update date |
| updated_from | public_data | Designates the source of an update. [List of sources](#updated_from) |
| min_wgs84lat | 59.30 | Minimum WGS84 latitude (bounding box) |
| max_wgs84lat | 59.45 | Maximum WGS84 latitude (bounding box) |
| min_wgs84lon | 13.40 | Minimum WGS84 longitude (bounding box) |
| max_wgs84lon | 13.55 | Maximum WGS84 longitude (bounding box) |

## Raw request
```
curl https://api-prod.valueguard.se/v2/residential/registry/markups?access_token={ACCESS_TOKEN}&offset={OFFSET}&limit={LIMIT}&{SEARCH_CRITERA AS VALUE-KEY PAIR &id="22133"...}
```
