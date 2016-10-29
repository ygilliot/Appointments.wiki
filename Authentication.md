## Authentication
**Appointments API supports OAuth Bearer Token authentication.**

To connect the API with your webApp use the following url (from root) to start authentication (POST): [/api/Token](/api/Token).  
In the body of your request set the following parameters:
* **grant_type:** password
* **username:** {your username}
* **password:** {your password}

In return, you will receive a token in the response using the following pattern:
```json
{
  "access_token": "{your token}",
  "token_type": "bearer",
  "exipres_in": 99999,
  "userName": "{your username}"
}
```
Then in your API calls you'll have to set the token in your requests header.  
In Authorization header put the token using the following pattern:  
`Authorization: Bearer {your token}`