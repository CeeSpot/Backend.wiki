## Get settings

Method
```
GET
```
URL
```
API_URL/api/spaces
```

### Data returned

Failed to get spaces
```
{
    "success": true,
    "data": "Failed to get spaces"
}
```
Got spaces
```
{
    "success": true,
    "data": [
        {
            "id": 6,
            "title": "Groene kamer",
            "description": "Heel erg groen",
            "short_description": "super groen",
            "capacity": 12,
            "costs": "300 / period",
            "targets": "Bla,blabla,bla",
            "facilities": "Wifi"
        }
    ]
}
```

***

## Get spaces by id

Method
```
GET
```
URL
```
API_URL/api/spaces/:space_id
```

### Data returned

Failed to get space
```
{
    "success": true,
    "data": "Failed to get space"
}
```
Failed to get space reservations
```
{
    "success": true,
    "data": "Failed to get space reservations"
}
```
Got space
```
{
    "success": true,
    "data": {
        "id": 6,
        "title": "Groene kamer",
        "description": "Heel erg groen",
        "short_description": "super groen",
        "capacity": 12,
        "costs": "300 / period",
        "targets": "Bla,blabla,bla",
        "facilities": "Wifi",
        "reservations": [
            {
                "start": "2019-01-29T10:30:00.000Z",
                "end": "2019-01-29T13:30:00.000Z",
                "name": "Mikey d TheBest",
                "email": "mthebest@bestuh.nl",
                "space_id": 6,
                "phone": "234443",
                "space_title": "Groene kamer"
            },
            {
                "start": "2019-02-14T10:26:00.000Z",
                "end": "2019-02-14T15:26:00.000Z",
                "name": "Mikey d TheBest",
                "email": "mthebest@bestuh.nl",
                "space_id": 6,
                "phone": "dfsfds",
                "space_title": "Groene kamer"
            },
            {
                "start": "2019-01-25T12:46:00.000Z",
                "end": "2019-01-25T12:54:00.000Z",
                "name": "Admin Admin",
                "email": "thaman663@gmail.com",
                "space_id": 6,
                "phone": "832938",
                "space_title": "Groene kamer"
            }
        ]
    }
}
```

***

## Book space

Method
```
POST
```
URL
```
API_URL/api/spaces/book
```
Headers
```
Content-Type: application/x-www-form-urlencoded,
x-access-token: YOUR_API_TOKEN
```

Body

| Key| Value| Type | OPTIONAL |
| ------------- |:-------------:| :-----:|----:|
| date| YYYY-MM-DD|date|NO|
| start| HH:mm:ss|time|NO|
| end| HH:mm:ss|time|NO|
| name| Name of person booking|string|NO|
| email| email of person booking|string|NO|
| phone| phone of person booking|string|NO|
| space_id| space id|integer|NO|
| member_id| member id|integer|YES|
| space title| title of space to book|string|NO|

Send as
```
reservation: {
    body
}
```

### Data returned

No token provided
```
{
    "success": false,
    "authorised": false,
    "data": "No token provided."
}
```
Invalid token provided
```
{
    "success": false,
    "authorised": false,
    "data": "Failed to authenticate token."
}
```
Not sufficient access to the system
```
{
    "success": false,
    "authorised": false
}
```
Failed to get the space
```
{
    "success": false,
    "data": "Failed to get spaces."
}
```
Space not available
```
{
    "success": false,
    "data": {
        "message": "Room is already booked"
    }
}
```
Failed to add booking
```
{
    "success": false,
    "data": "Failed to add booking",
    "authorised": true
}
```
Added booking
```
{
    "success": true,
    "data": QUERY_RETURN,
    "authorised": true
}
```

***

## Add space

Method
```
POST
```
URL
```
API_URL/api/spaces/add
```
Headers
```
Content-Type: application/x-www-form-urlencoded,
x-access-token: YOUR_API_TOKEN
```
Prerequisite
```
Your logged in user must be of type ADMIN
```

Body

| Key| Value| Type | OPTIONAL |
| ------------- |:-------------:| :-----:|----:|
| title| title of space|string|NO|
| description| descr of space|string|NO|
| short_description| short descr of space|string|NO|
| capacity| capacity of space|string|NO|
| costs| costs of space|string|NO|
| targets| targets of space|string|NO|
| facilities| facilities of space|string|NO|

Send as
```
space: {
    body
}
```

### Data returned

No token provided
```
{
    "success": false,
    "authorised": false,
    "data": "No token provided."
}
```
Invalid token provided
```
{
    "success": false,
    "authorised": false,
    "data": "Failed to authenticate token."
}
```
Not sufficient access to the system
```
{
    "success": false,
    "authorised": false
}
```
Failed to add the space
```
{
    "success": false,
    "data": "Failed to add space.",
    "authorised": true
}
```
Added space
```
{
    "success": true,
    "data": QUERY_RETURN,
    "authorised": true
}
```

***

## Update space

Method
```
PUT
```
URL
```
API_URL/api/spaces/update
```
Headers
```
Content-Type: application/x-www-form-urlencoded,
x-access-token: YOUR_API_TOKEN
```
Prerequisite
```
Your logged in user must be of type ADMIN
```

Body

| Key| Value| Type | OPTIONAL |
| ------------- |:-------------:| :-----:|----:|
| id| id of space|integer|NO|
| title| title of space|string|NO|
| description| descr of space|string|NO|
| short_description| short descr of space|string|NO|
| capacity| capacity of space|string|NO|
| costs| costs of space|string|NO|
| targets| targets of space|string|NO|
| facilities| facilities of space|string|NO|

Send as
```
space: {
    body
}
```

### Data returned

No token provided
```
{
    "success": false,
    "authorised": false,
    "data": "No token provided."
}
```
Invalid token provided
```
{
    "success": false,
    "authorised": false,
    "data": "Failed to authenticate token."
}
```
Not sufficient access to the system
```
{
    "success": false,
    "authorised": false
}
```
Failed to update the spaces
```
{
    "success": false,
    "data": "Failed to update space.",
    "authorised": true
}
```
Updated space
```
{
    "success": true,
    "data": QUERY_RETURN,
    "authorised": true
}
```

***

## Delete space

Method
```
DELETE
```
URL
```
API_URL/api/spaces/delete
```
Headers
```
Content-Type: application/x-www-form-urlencoded,
x-access-token: YOUR_API_TOKEN
```
Prerequisite
```
Your logged in user must be of type ADMIN
```

Body

| Key| Value| Type | OPTIONAL |
| ------------- |:-------------:| :-----:|----:|
| space_id| id of space|integer|NO|

### Data returned

No token provided
```
{
    "success": false,
    "authorised": false,
    "data": "No token provided."
}
```
Invalid token provided
```
{
    "success": false,
    "authorised": false,
    "data": "Failed to authenticate token."
}
```
Not sufficient access to the system
```
{
    "success": false,
    "authorised": false
}
```
Failed to delete the space
```
{
    "success": false,
    "data": "Failed to delete space.",
    "authorised": true
}
```
Deleted space
```
{
    "success": true,
    "data": QUERY_RETURN,
    "authorised": true
}
```

***

## Get space requests

Method
```
GET
```
URL
```
API_URL/api/requests/spaces/requests
```
Headers
```
Content-Type: application/x-www-form-urlencoded,
x-access-token: YOUR_API_TOKEN
```
Prerequisite
```
Your logged in user must be of type ADMIN
```

Body

| Key| Value| Type | OPTIONAL |
| ------------- |:-------------:| :-----:|----:|
| space_id| id of space|integer|NO|

### Data returned

No token provided
```
{
    "success": false,
    "authorised": false,
    "data": "No token provided."
}
```
Invalid token provided
```
{
    "success": false,
    "authorised": false,
    "data": "Failed to authenticate token."
}
```
Not sufficient access to the system
```
{
    "success": false,
    "authorised": false
}
```
Failed to get spaces requests
```
{
    "success": false,
    "data": "Failed to get spaces requests.",
    "authorised": true
}
```
Get spaces requests
```
{
    "success": true,
    "data": [
        {
            "id": 6,
            "date": "2019-01-16T23:00:00.000Z",
            "start": "12:29:00",
            "end": "14:29:00",
            "name": "zcxzc",
            "email": "xzcxzcz",
            "space_id": 7,
            "phone": "xzczc",
            "member_id": null,
            "approved": 0,
            "space_title": "Groene kamer"
        },
        {
            "id": 10,
            "date": "2019-01-19T23:00:00.000Z",
            "start": "16:29:00",
            "end": "18:29:00",
            "name": "Albertwer Einstein",
            "email": "123password@pass.com",
            "space_id": 7,
            "phone": "43574634",
            "member_id": null,
            "approved": 0,
            "space_title": "Blauwe kamerrr"
        },
        {
            "id": 16,
            "date": "2019-01-30T23:00:00.000Z",
            "start": "16:30:00",
            "end": "21:00:00",
            "name": "Atsumi Sato",
            "email": "atsumi@ceecee.community",
            "space_id": 7,
            "phone": "0640656929",
            "member_id": null,
            "approved": 0,
            "space_title": "Blauwe kamerrr"
        }
    ],
    "authorised": true
}
```

***

## Update space state

Method
```
PUT
```
URL
```
API_URL/api/requests/spaces/state
```
Headers
```
Content-Type: application/x-www-form-urlencoded,
x-access-token: YOUR_API_TOKEN
```
Prerequisite
```
Your logged in user must be of type ADMIN
```

Body

| Key| Value| Type | OPTIONAL |
| ------------- |:-------------:| :-----:|----:|
| id| id of reservation|integer|NO|
| approved| 1 or 0|integer|NO|

Send as
```
reservation: {
    body
}
```

### Data returned

No token provided
```
{
    "success": false,
    "authorised": false,
    "data": "No token provided."
}
```
Invalid token provided
```
{
    "success": false,
    "authorised": false,
    "data": "Failed to authenticate token."
}
```
Not sufficient access to the system
```
{
    "success": false,
    "authorised": false
}
```
Failed to update space reservation
```
{
    "success": false,
    "data": "Failed to update space reservation.",
    "authorised": true
}
```
Updated space reservation
```
{
    "success": true,
    "data": QUERY_RETURN,
    "authorised": true
}
```