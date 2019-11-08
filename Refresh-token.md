## Refresh the access_token

``` Python
import valueguard

...

vgClient.renew_access_token()

```


## Raw request
```
# POST
https://api.valueguard.se/oauth/token?client_id=api&grant_type=refresh_token&refresh_token={REFRESH_TOKEN}
```