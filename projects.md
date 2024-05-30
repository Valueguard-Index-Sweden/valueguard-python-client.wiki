
## Get saved projects

The code below gives an example of how to use the client to get saved projects.
```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

print(vgClient.projects(search_criteria={
    "limit":"10",
}))
```
## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| id | ID of the project | a5bb766e-453d-4e85-a92c-f2c51b86c332 |
| name | Name of the project | Bergslagsresan 155 |
| created_at | Date when the project was created | 2023-11-23 |
| updated_at | Date when the project was updated | 2024-01-01 |
| updated_at | Date when the project was updated | 2024-01-01 |
| updated_at | Date when the project was updated | 2024-01-01 |
| updated_at | Date when the project was updated | 2024-01-01 |
| updated_at | Date when the project was updated | 2024-01-01 || updated_at | Date when the project was updated | 2024-01-01 |


## Search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| limit | Number of projects returned | 10 |


## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/projects?access_token={access_token}&limit=10
```

