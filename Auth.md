# Authorization
Request a POST as json to ./auth along with email and password. 

## Example
```json
POST http://localhost:3600/auth

Content-Type: application/json

{
    "email": "admin@admin.com",
    "password": "admin"
}
```
Returns

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI1ZTdlOTNlYTExMDY3MDQwYTBkMmM3MDgiLCJlbWFpbCI6ImFkbWluQGFkbWluLmNvbSIsInBlcmtleSI6IjRyQ3BvUzQxR0FzWXYicHJvdmlkZXIiOiJlbWFpbCIsIm5hbWUiOiJBZG1pbkZpcnN0TmFtZSBBZG1pbkxhc3ROYW1lIiwicmVmcmVzaEtleSI6IjRyQ3BvUzQxR0FzWXY1dS9zc2lVbUE9PSIsImlhdCI6MTU4NTM1ODk0NX0.l4eJN1ZJ_hUxGOgPt4hvjbUDZsNilj8HsXh02oOIHvU",
  "refreshToken": "TVI5U3ZjNXByTW1vT0tleSI6IjRyQ3BvUzQxR0FzWXYUJZTVVQd3JEZmVkTDFFRFl1dk9jYW5kVnV6MFlFaWRrTlFMSWwyVndwVkFGUkhMSjcyOWc9PQ=="
}
```

**accessToken** will be used a Bearer Token for the authentication


## How to Use the AccessToken

Use the AccessToken with pre-fix Bearer to authorize your request

Usage
```json
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI1ZTdlOTNlYTExMDY3MDQwYTBkMmM3MDgiLCJlbWFpbCI6ImFkbWluQGFkbWluLmNvbSIsInBlcm1pc3Npb25MZXZlbCI6MjA0OCwicHJvdmlkZXIiOiJlbWFpbCIsIm5hbWUiOiJBZG1pbkZpcnN0TmFtZSBBZG1pbkxhc3ROYW1lIiwicmVmcmVzaEtleSI6IjRyQ3BvUzQxR0FzWXY1dS9zc2lVbUE9PSIsImlhdCI6MTU4NTM1ODk0NX0.l4eJN1ZJ_hUxGOgPt4hvjbUDZsNilj8HsXh02oOIHvU


```
