# password reset

Sends an e-mail with a link to change the users password

### Parameters

| Field name  | Description | Example |
| ------------- | ------------- | ------------- | 
| email | Users e-mail | user@username.com | 

 
## Raw request
#### Post
```bash
curl https://api-prod.valueguard.se/v0/users/password/reset?email={email}
```