For an explanation of the Markups logic, please see [General Description](residential-registry-general-description-v2#markups-logic). This page describes `residential_registry_markup_v2`; v1's `residential_registry_markup` is described in the v1 documentation, see [Migrating from v1 to v2](migration-v1-to-v2).

## What a markup row is
Each row is a change of one home, published on a given day. As in v1, a row has the home's `id`, the fields that are new or changed (`BASE` and `INSERT` rows have all the home's fields), and three extra fields:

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

updated_at_min = "2026-02-11"

limit = 20000
i = 0
while True:
    data = vgClient.residential_registry_markups(offset=i, limit=limit, version="v2",
                                                 search_criteria={"updated_at_min": updated_at_min})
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

| Field name  | Type | Description |
| ------------- | ------------- | ------------- |
| change_type | varchar(6) | `BASE`, `INSERT`, `UPDATE` or `DELETE` |
| updated_from | varchar(60) | `public_data`, `private_user`, `ads`, `sales`, `commercial_site` or `valueguard_internal`
| grade | int2 | how reliable the match is, from 1 to 3 where 1 is the most reliable|

| change_type | Meaning | What to do |
| ------------- | ------------- | ------------- |
| `BASE` | the home as it was when v2 started. Delivered once for every home | insert or replace the home |
| `INSERT` | a new home | insert the home |
| `UPDATE` | the home has changed | update the delivered fields |
| `DELETE` | the home has been removed | delete the home. Use only `id` from the row |


| updated_from  |  Description |
| ----------- | --------- |
| public_data | official update from Lantmäteriet |
| private_user | update from someone who manually writes us to inform us of an error (usually resident) |
| ads | update originating in a broker ad for this object |
| sales | update originating in sales data |
| commercial_site | update where a user at some commercial site sends in corrections through that website |
| valueguard_internal | Updates of internal variables, for example vacation_like_home |

The primary key is `id`, `updated_at` and `updated_from`. If a home is changed twice and both changes are published the same day, you get one row: the latest.

## How to see if an object is deleted
- A home is deleted when its markup row has `change_type = 'DELETE'`. The registry itself only contains homes that exist.
- The fields `deleted` and `probability_deleted` do not exist in v2. In v1 `probability_deleted` was our estimate when we did not know which home of a group had been removed; v2 has no corresponding field.
- `DELETE` rows delivered in the first (`BASE`) delivery are ids from v1 that have no home in v2. These rows only have an `id`.
- Ids are never deleted and never reused: a deleted id will not come back as another home.
- The most frequent reasons for a home to be removed from the official registries are that it has been demolished, that it was wrongly registered and that it was merged with another home.

## How to use error_code
`error_code` (0–3) and `error_description` exist to inform you that there is some irregularity with a home, for example that the link to its address, entrance, building or property unit is uncertain or missing. See [Code lists](code-lists-v2#error_code-and-error_description) for all values. In v1 `error_code` was only 0 or 1.

## How to use updated_at to get only updates
`updated_at` is the day the row was published on the API server. A change that we detected on one day (`record_updated_at`) is therefore visible with an `updated_at` of the day it was published, which can be later.

We recommend that you set updated_at_min to the latest updated_at date you currently have for data where updated_from is 'public_data'. That way you will get all changes since then. Do not put the date when you get a notification from Valueguard that new updates are available since this update may include changes entered between this update and the last one.

`record_updated_at` is when we detected the change. Use it to see when something happened, not to select rows.

`updated_at` is a timestamp, but only the date is significant.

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
