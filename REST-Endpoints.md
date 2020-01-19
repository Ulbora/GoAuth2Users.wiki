# REST Endpoints

## Admin User Services

### Add User
```
Method: POST

URL: http://localhost:3001/rs/user/add
```


Request headers Example:
```
Content-Type = application/json
Authorization = bearer jwttokenFromGoAuth2
clientId = 10

```
Request Body Example:
```
{
   "username":"tester1",
   "password":"tester1",
   "enabled":true,
   "emailAddress":"tester1@tester1.com",
   "firstName":"tester1",
   "lastName":"tester1",
   "roleId":1,
   "clientId":255
   
}
```
Response:
```
{
   "success": true,
   "id": 34
}
```
---
