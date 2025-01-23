# password reset

Reset users password

### Parameters

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| email | Users e-mail | user@username.com | 

 
## Raw request
#### Post
```bash
curl https://api.valueguard.se/v0/users/password/reset?email={email}
```