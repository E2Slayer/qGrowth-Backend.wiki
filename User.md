# Users
A List of APIs related to Users

## Create a User
POST a json to ./users with firstname, lastname, email, password

### Example
```json
POST http://localhost:3600/users
Content-Type: application/json

{
    "firstName": "First233",
    "lastName": "Last233",
    "email": "email@ndke.com",
    "password": "dasdsad333"
}
```

## Get the List of all current Users
GET ./users

You must use the authorization you have gotten from Auth in order to retrieve data. 
Otherwise, you will get the 401 respond.

### Example
```json
GET localhost:3600/users

Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI1ZTdlOTNlYTExMDY3MDQwYTBkMmM3MDgiLCJlbWFpbCI6ImFkbWluQGFkbWluLmNvbSIsInBlcm1pc3Npb25MZXZlbCI6MjA0OCwicHJvdmlkZXIiOiJlbWFpbCIsIm5hbWUiOiJBZG1pbkZpcnN0TmFtZSBBZG1pbkxhc3ROYW1lIiwicmVmcmVzaEtleSI6IjRy25MZXZxR0FzWXY1dS9zc2lVbUE9PSIsImlhdCI6MTU4NTM1ODk0NX0.l4eJN1ZJ_hUxGOgPt4hvjbUDZsNilj8HsXh02oOIHvU

```

### Result
```json
[
  {
    "_id": "5e7e7e6e11067040a0d2c701",
    "firstName": "First2",
    "lastName": "Last2",
    "email": "email@ndke.com",
    "password": "CAN6UNsIEdRcCvP0+DR2Wg==$sE9CBYScly0sQsed+nKlQO+P+/iwA7gNOFsQt+AwNCAprhHU/Dls1e7VVnVJUGCIhVw2CU/12szk/U/WZOa5Kw==",
    "permissionLevel": 1,
    "__v": 0,
    "id": "5e7e7e6e11067040a0d2c701"
  },
  {
    "_id": "5e7e7e8011067040a0d2c702",
    "firstName": "First23",
    "lastName": "Last23",
    "email": "email@ndke.com",
    "password": "yZjy1RNwWkD2lR9Nvozbsw==$lJYV+Ia41WgHV057ULRxlIE5qemfAhmJv8Xl218S7Yzwj1acbgZyQdKmTo2CHb+lgsd/ndcqPyDB4vtr9KopSA==",
    "permissionLevel": 1,
    "__v": 0,
    "id": "5e7e7e8011067040a0d2c702"
  },
  {
    "_id": "5e7e7ec611067040a0d2c703",
    "firstName": "First23333",
    "lastName": "Last24",
    "email": "email@ndke.com",
    "password": "yYGrogMCNgk1ubMRtyDHhg==$nrTh3MeC97tv4UGdA6PXMn7k9hniFHlppNSOhi0OSvHO7dAgUdSmul5BxRx6lXE0J/N2Ga+fgLeJydNcaxDLJg==",
    "permissionLevel": 1,
    "__v": 0,
    "id": "5e7e7ec611067040a0d2c703"
  },
```

# Search/Update/Delete a User's Data

## Get a Single User
GET ./users/:userid
Replace ":userid" with the userid that you are looking for

You must use the authorization you have gotten from Auth in order to retrieve data. 
Otherwise, you will get the 401 respond.

### Example

```json
GET localhost:3600/users/5e7e936b11067040a0d2c707

Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI1ZTdlOTNlYTExMDY3MDQwYTBkMmM3MDgiLCJlbWFpbCI6ImFkbWluQGFkbWluLmNvbSIsInBlcm1pc3Npb25MZXZlbCI6MjA0OCwicHJvdmlkZXIiOiJlbWFpbCIsIm5hbWUiOiJBZG1pbkZpcnN0TmFtZSBBZG1pbkxhc3ROYW1lIiwicmVmcmVzaEtleSI6IjRy25MZXZxR0FzWXY1dS9zc2lVbUE9PSIsImlhdCI6MTU4NTM1ODk0NX0.l4eJN1ZJ_hUxGOgPt4hvjbUDZsNilj8HsXh02oOIHvU
```

### Result
```json
{
  "firstName": "First23333",
  "lastName": "Last2",
  "email": "email@ndk444e.com",
  "password": "DQVPhY9YzqYmEDiv9Xux7g==$p4mNn2mHvFHE31QhIF0aPRIUfEgNdo2Yk8mb0o5IKFWrwIWzNz1a65IRPN1nCvmFpCNZrCMMOPWgTiXxyh+cWA==",
  "permissionLevel": 1,
  "id": "5e7e936b11067040a0d2c707"
}
```

## Update a User
PATCH ./users/:userid
Replace ":userid" with the userid that you are looking for

Use a json to describe which element you want to modify

You must use the authorization you have gotten from Auth in order to retrieve data. 
Otherwise, you will get the 401 respond.

### Example
```json
PATCH localhost:3600/users/5e7e936b11067040a0d2c707

Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI1ZTdlOTNlYTExMDY3MDQwYTBkMmM3MDgiLCJlbWFpbCI6ImFkbWluQGFkbWluLmNvbSIsInBlcm1pc36IjRyQ3BXZlbCI6MjA0OCwicHJvdmlkZXIiOiJlbWFpbCIsIm5hbWUiOiJBZG1pbkZpcnN0TmFtZSBBZG1pbkxhc3ROYW1lIiwicmVmcmVzaEtleSI6IjRyQ3BvUzQxR0FzWXY1dS9zc2lVbUE9PSIsImlhdCI6MTU4NTM1ODk0NX0.l4eJN1ZJ_hUxGOgPt4hvjbUDZsNilj8HsXh02oOIHvU

{
    "firstName": "tester13",
    "lastName": "tester14"
}

```

## Delete a User
DELETE ./users/:userid
Replace ":userid" with the userid that you are looking for

You must use the authorization you have gotten from Auth in order to retrieve data. 
Otherwise, you will get the 401 respond.
