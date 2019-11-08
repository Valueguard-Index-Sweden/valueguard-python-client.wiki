# Access Token

## Generate access_token
Note that the token will be stored inside the client here
```Python
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")
```
### To print the access_token and refresh_token
```Python
print(vgClient.access_token)
print(vgClient.refresh_token)
```

> The access_token will only be valid for about 1,5h. After that can you generate a new one by using the [refresh_token](../refresh_token)

### This is the same thing as:
### POST
> https://api.valueguard.se/oauth/token?client_id=api&grant_type=password&username={USERNAME}&password={PASSWORD}
