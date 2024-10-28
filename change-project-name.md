
## Change the name for a project

The code below gives an example of how to use the client to change the projection name.

```python3
import valueguard

vgClient = valueguard.Client()
vgClient.authenticate("<username>", "<password>")

print(vgClient.change_projection_name({"id":<ID>,"name":<New name>}))
```

## Body
| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| name | New name of project | New valuation 123 |


## Raw request
#### POST 
```bash
curl https://api.valueguard.se/v1/projects/<project-ID>/name?access_token={access_token}
```

