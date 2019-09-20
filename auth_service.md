# AuthService

```python
from valueguard_client import authentication

auth_service_username = "<USERNAME>"
auth_service_password = "<PASSWORD>"
auth_service_data_user = "python-client-lib"

auth_service_token = authentication.auth_service(auth_service_username, auth_service_password, auth_service_data_user)
```