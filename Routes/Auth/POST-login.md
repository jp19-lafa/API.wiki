# POST /auth/login

Authenticate the user using his/her credentials.

### HTTP Request

```
POST https://api.farmlab.team/auth/login
```
### Request parameters

Do not supply request params with this method.

### Optional request headers

| Name | Value |
|:-----|:------|
| accept | application/json |

### Request body

In the request BODY, provide the following body parameters with values.

| Key | Type | Description |
|:----|:-----|:------------|
| email | string | The username of the current user. |
| password | string | The password of the current user. |

### Example

##### Request

```
POST https://api.farmlab.team/auth/login

BODY
{
    "email": "admin@farmlab.team",
    "password": "IAmAdministrator"
}
```

##### Response

```json
{
    "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdWRpZW5jZSI6ImF1ZDoqIiwiaXNzdWVyIjoiRmFybUxhYlRlYW0iLCJzdWIiOiI1ZGE5ZjlkODM4NWNjZTE4MjlhNjYzYmIiLCJpYXQiOjE1NzE5OTA5NDQsImV4cCI6MTU3MjA3NzM0NH0.NCcrBGBhJnDwKjSFu8vq3c-I8pZ9j5mRJBfHO7Eut_I",
    "refresh": "d70d5530-1fb1-485a-ae6b-3c8cafa2703f"
}
```

### Remarks
None