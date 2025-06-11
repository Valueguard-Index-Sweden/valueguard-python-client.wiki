The code below gives an example of how to use the client to get index data
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

print(vgClient.index_normalized(search_criteria={
    "id":110001800403
}))
```


## Required search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| id | Index id | 110001800403 |


## Optional search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| reference_date | Reference date | 2017-12-24 | 
| reference_value | Reference value | 157 | 




## Raw request
#### Get
```bash
curl https://api-prod.valueguard.se/v1/index/normalized?access_token={access_token}&id={id}
```

