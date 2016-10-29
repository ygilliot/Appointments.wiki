# Welcome to the Appointments wiki!
This page is dedicated to Appointments API functionnalities.

## Release notes (semver):

### 0.2.0 *2016-10-18*
Provides functionalities in API for SignalR users.  
Versionning support : format /api/v{version}/{controller}/{action}
> * **People Controller** Initial implementation.
> * **Appointment Controller** Initial implementation.Initial implementation. Actions trigger SignalR Notifications.
> * **Calendar Hub** Initial implementation. Initial implementation.

### 0.1.0 *2016-10-15*
First **Pre release**. Provides functionalities to register and authenticate.
> * **Account Controller** Initial implementation. SignalR Hub Subscribe and Unsubscribe methods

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

## HTTP Status Guidelines
| Code          | Description   | What it really means for a client of the Web API  |
| ------------- |:-------------:| -----|
| 200           | OK            | It worked! |
| 201           | Created       | The resource was created OK! |
| 304           | Not Modified  | The client can use the cached version of this resource, because nothing has changed. |
| 400           | Bad Request   | The client did something wrong. The request has bad syntax or cannot be fulfilled. |
| 401           | Not Authorized| The Web API is requesting the client to authenticate. |
| 403           | Forbidden     | The server understood the request, but is refusing to fulfill it due to restrictions in the client's authorization. Do not try again. |
| 404           | Not Found     | The resource was not found. There is nothing on that endpoint URI. |
| 500           | Internal Server Error | It worked! | The author of the service did something wrong. Something went bad on the server. (IOW: the Web API is fucked up)
