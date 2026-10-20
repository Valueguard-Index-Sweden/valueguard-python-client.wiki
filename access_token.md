# Access Token

## Generate access_token
Note that the token will be stored inside the client here
```Python
import valueguard

vgClient = valueguard.Client()
vgClient.server_url="https://api-prod.valueguard.se"
vgClient.authenticate("<username>", "<password>")
```
### To print the access_token and refresh_token
```Python
print(vgClient.access_token)
print(vgClient.refresh_token)
```

> The access_token will only be valid for about 1,5h. To refresh the validation time use the [refresh_token](refresh_token)

### Raw request:
### POST
> https://api-prod.valueguard.se/oauth/token?client_id=api&grant_type=password&username={USERNAME}&password={PASSWORD}


### Curl
```
curl --location --request POST 'https://api-prod.valueguard.se/oauth/token?client_id=api&grant_type=password&username={USERNAME}&password={PASSWORD}'
```