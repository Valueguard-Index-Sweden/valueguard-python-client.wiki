## Get integration redirect

Gives a url for redirecting purposes for integration

## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| url | Redirect url | www.integration-valueguard-url-example.com | 


## Search criteria fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| integration_type | Type of integration | ???? | 
| intregration_id | ID of integration | 123Abc | 


## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/integration?integration_type={integration_type}&intregration_id={intregration_id}
```