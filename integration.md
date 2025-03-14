## Get integration

Gives a url for redirecting purposes for integration

## Field list

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| url | Redirect url | www.integration-valueguard-url-example.com | 


## Input fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| access_token | Access token at Valueguard | ey1235asdga2341da....1sha2asd | 
| customer_access_token | Access token for customer | 12hlamci25s | 
| customer_refresh_token | Refresh token for customer | 4anb82md200dl | 
| integration_type | Type of integration | valueguard | 
| intregration_id | ID of integration | 123Abc | 


## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/integration?access_token={access_token}&customer_access_token={customer_access_token}&customer_refresh_token={customer_refresh_token}&integration_type={integration_type}&intregration_id={intregration_id}
```