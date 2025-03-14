## Get integration redirect

Redirects for integration purposes

## Input fields

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| customer_access_token | Access token for customer | 12hlamci25s | 
| integration_type | Type of integration | valueguard | 
| intregration_id | ID of integration | 123Abc | 


## Raw request
#### Get
```bash
curl https://api.valueguard.se/v1/integration/redirect?customer_access_token={customer_access_token}&integration_type={integration_type}&intregration_id={intregration_id}
```