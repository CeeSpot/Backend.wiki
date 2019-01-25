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