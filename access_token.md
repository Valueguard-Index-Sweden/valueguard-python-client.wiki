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

### This is the same thing as:
### POST
> https://api.valueguard.se/oauth/token?client_id=api&grant_type=password&username={USERNAME}&password={PASSWORD}
