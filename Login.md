## Schema

| Field | Type | Description | Mandatory | Notes |
| ----- | ---- | ----------- | --------- | ----------- |
| usernameOrEmail | string | Username or email of user | Yes | |
| password | string | Password of user | Yes | Must be between 8 and 64 characters, and contain 1 uppercase letter, 1 lowercase letter, 1 digit, 1 special character. |

## Request example
```
{
  "usernameOrEmail": "tester",
  "password": "PassWord007!"
}
```

## Response example
```
{
  "user": {
    "id": 1,
    "username": "tester",
    "roleName": "ROLE_RECRUITER" 
  },
  "token": "eyb20f52dc9cc8a982fa13a8cdd2cf79c9fbc76c7c3c26a39ca84eda802fee5df5",
  "tokenType": "jwt"
}
```