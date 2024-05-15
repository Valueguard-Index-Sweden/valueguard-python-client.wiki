
## Delete projects

The code below gives an example of how to use the client to delete a project.
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

print(vgClient.project_delete(search_criteria={
    "id":"a5bb766e-453d-4e85-a92c-f2c51b86c332",
}))
```
## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| id | ID of the project | a5bb766e-453d-4e85-a92c-f2c51b86c332 |
| name | Name of the project | Bergslagsresan 155 |
| created_at | Date when the project was created | 2023-11-23 |
| updated_at | Date when the project was updated | 2024-01-01 |
| search_criteria | saved search_criteria | { ads_reference{}, sales_reference{} } |


## Search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| id | ID of the project | a5bb766e-453d-4e85-a92c-f2c51b86c332 |


## Raw request
#### Delete
```bash
curl https://api.valueguard.se/v1/project-delete?access_token={access_token}&id=a5bb766e-453d-4e85-a92c-f2c51b86c332
```

