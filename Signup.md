## Schema
| Field | Type | Description | Mandatory | Notes |
| ----- | ---- | ----------- | --------- | ----------- |
| username | string | Username of user | Yes | Can contain letters, numbers, underscore, hyphens and dots. |
| email | string | Email address of user | Yes | Must match email pattern. |
| password | string | Password of user | Yes | Must be between 8 and 64 characters, and contain 1 uppercase letter, 1 lowercase letter, 1 digit, 1 special character. |
| mobile | string | Phone number of user | Yes | Must be 10 digits long, and contain only numbers. |
| city | string | City of user | Yes | |
| country | string | Country of user | Yes | |
| roleName | string | Role of user | Yes | Can be only "Recruiter" or "Admin" |
| comments | string | Comments of user for administrators | No |

## Request example
```
{
  "username": "tester",
  "email": "tester@mail.com",
  "password": "PassWord007!",
  "mobile": "1234567890",
  "city": "The City",
  "country": "The Country",
  "roleName": "ROLE_RECRUITER",
  "comments": "Comments here"
}
```

## Response example
```
{
  "id": 1
}
```