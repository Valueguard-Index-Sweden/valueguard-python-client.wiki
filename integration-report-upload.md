## Post integration report

Post for upload of integration report

## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| status | Information if the post request was successful | {status:ok} | 


## Input fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| customer_access_token | Access token for customer | 12hlamci25s | 
| project_id | ID of the project at Valueguard | 112s924a-asda-24as-22fa-hhasad1234a | 


## Raw request
#### Post
```bash
curl https://api.valueguard.se/v1/integration/report/upload?access_token={access_token}&project_id={project_id}
```