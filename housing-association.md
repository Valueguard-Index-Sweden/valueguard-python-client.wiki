## Get housing association

The code below gives an example of how to use the client to get a housing association.
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")


print(vgClient.housing_association(search_criteria={
    "id":"1234-45"
}))
```

## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| id | Organisation number of the housing association | 123456-7891 | 
| name | Name of the housing association |  Brf Uppsala |
| rt90x | X-coordinate (longitude) from RT90. <br> a Swedish positioning system by LMV used before 2007 | 6586700 |  
| rt90y |  Y-coordinate (latitude) from RT90. <br> a Swedish positioning system by LMV used before 2007  | 1367905 |
| reports | List of available annual reports for the housing association. Accessed via the second housing association reports endpoint. | [{"year":"2024"}] |

## Search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| id | Organisation number of the housing association | 1234-45 | 


## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/housing-association/{id}?access_token={access_token}
```