## Getting a list of all events

METHOD
```
GET
```
URL
```
API_URL/api/events
```

### Data returned

When everything goes right:
```
{
    "success": true,
    "message": [
        {
            "id": 1,
            "title": "Test",
            "description": "Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Aenean commodo ligula eget dolor. Aenean massa. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus.",
            "start": "2018-12-12T08:00:00.000Z",
            "end": "2018-12-12T12:00:00.000Z",
            "picture": null
        },
        {
             another event object, and so on
        }
    ]
}
```
When something goes wrong:
```
{
    "success": false,
    "message": "Something went wrong"
}
```

## Getting a list of all events when authenticated

METHOD
```
GET
```
URL
```
API_URL/api/events
```
HEADERS
```
x-access-token: YOUR_JWT_TOKEN_IN_STRING_FORMAT
```
### Data returned

When everything goes right:
```
{
    "success": true,
    "message": [
        {
            "id": 1,
            "title": "Test",
            "description": "Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Aenean commodo ligula eget dolor. Aenean massa. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus.",
            "start": "2018-12-12T08:00:00.000Z",
            "end": "2018-12-12T12:00:00.000Z",
            "picture": null,
            "color": "#00FF00",
            "attend": true
        },
        {
             another event object, and so on
        }
    ]
}
```
When something goes wrong:
```
{
    "success": false,
    "message": "Something went wrong"
}
```

## Add a user to a event

METHOD
```
POST
```
URL
```
API_URL/api/events/userevent
```
HEADERS
```
x-access-token: YOUR_JWT_TOKEN_IN_STRING_FORMAT
```

### Data returned

When everything goes right:
```
{
    "success": true,
    "message": {
        "fieldCount": 0,
        "affectedRows": 1,
        "insertId": 42,
        "serverStatus": 2,
        "warningCount": 0,
        "message": "",
        "protocol41": true,
        "changedRows": 0
    }
}
```
No token provided:
```
{
    "success": false,
    "auth": false,
    "message": "No token provided."
}
```
Failed to authenticate:
```
{
    "success": false,
    "auth": false,
    "message": "Failed to authenticate token."
}
```
When something goes wrong:
```
{
    "success": false,
    "message": "Failed to assign you to this event!"
}
```

## Delete a user from a event

METHOD
```
DELETE
```
URL
```
API_URL/api/events/userevent
```
HEADERS
```
x-access-token: YOUR_JWT_TOKEN_IN_STRING_FORMAT
```

### Data returned

When everything goes right:
```
{
    "success": true,
    "message": "Successfully removed from the event"
}
```
No token provided:
```
{
    "success": false,
    "auth": false,
    "message": "No token provided."
}
```
Failed to authenticate:
```
{
    "success": false,
    "auth": false,
    "message": "Failed to authenticate token."
}
```
When something goes wrong:
```
{
    "success": true,
    "message": "Failed to remove from the event"
}
```

## Add a new event

METHOD
```
POST
```
URL
```
API_URL/api/events/add
```
BODY

| Key| Value| Type | OPTIONAL |
| ------------- |:-------------:| :-----:|----:|
| title| Test event | string| NO |
| description| Lorem ....|string|YES|
| start| 2018-12-07 14:01:00 |Datetime|NO|
| end| 2018-12-08 14:01:00 |Datetime |NO|
| small_description| Lorem .... |string|YES|
| location_name | Ceespot|string|NO|
| location_street | FooBarStreet|string|NO|
| location_postalcode | 1234 AB|string|NO|
| location_number | 5|string|NO|
| location_city| Enschede |string|NO|
| id| 4|int|NO|

### Data returned

When everything goes right:
```
{
        "fieldCount": 0,
        "affectedRows": 1,
        "insertId": 42,
        "serverStatus": 2,
        "warningCount": 0,
        "message": "",
        "protocol41": true,
        "changedRows": 0
}
```
When something goes wrong:
```
{
    "code": "ER_BAD_NULL_ERROR",
    "errno": 1048,
    "sqlMessage": "Column 'title' cannot be null",
    "sqlState": "23000",
    "index": 0,
    "sql": "INSERT INTO events SET `title` = NULL, `description` = NULL, `start` = NULL, `end` = NULL"
}
```

## Delete a event

METHOD
```
DELETE
```
URL
```
API_URL/api/events/delete
```

### Data returned

When everything goes right:
```
{
        "fieldCount": 0,
        "affectedRows": 1,
        "insertId": 42,
        "serverStatus": 2,
        "warningCount": 0,
        "message": "",
        "protocol41": true,
        "changedRows": 0
}
```
When something goes wrong:
```
{
    "fieldCount": 0,
    "affectedRows": 0,
    "insertId": 0,
    "serverStatus": 2,
    "warningCount": 0,
    "message": "",
    "protocol41": true,
    "changedRows": 0
}
```

## Update Event

Method
```
PUT
```
URL
```
API_URL/api/events/update
```
Headers
```
Content-Type: application/x-www-form-urlencoded
```
BODY

| Key| Value| Type | OPTIONAL |
| ------------- |:-------------:| :-----:|----:|
| title| Test event | string| NO |
| description| Lorem ....|string|YES|
| start| 2018-12-07 14:01:00 |Datetime|NO|
| end| 2018-12-08 14:01:00 |Datetime |NO|
| small_description| Lorem .... |string|YES|
| location_name | Ceespot|string|NO|
| location_street | FooBarStreet|string|NO|
| location_postalcode | 1234 AB|string|NO|
| location_number | 5|string|NO|
| location_city| Enschede |string|NO|
| id| 4|int|NO|

### Data returned
When a event is successfully updated:
```
{
    "success": true,
    "message": "Successfully updated event."
}
```
When anything else goes wrong
```
{
    "success": false,
    "message": "Failed to update event."
}
```

## Getting a list of one event

METHOD
```
GET
```
URL
```
API_URL/api/event/:event_id
```

### Data returned

When everything goes right:
```
{
    "success": true,
    "message": {
        "id": 11,
        "title": "Mijn event2",
        "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nunc a imperdiet nunc, in viverra sapien. Duis vestibulum erat sit amet lobortis finibus. Etiam tristique arcu quis mauris commodo, id malesuada lorem dictum. Suspendisse eget orci ipsum. Nullam nec bibendum erat, at posuere mi. Cras blandit suscipit vestibulum.Nunc a imperdiet nunc, in viverra sapien. Duis vestibulum erat sit amet lobortis finibus.",
        "small_description": "Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Aenean commodo ligula eget dolor. Aenean massa. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus.",
        "start": "2018-12-11T12:00:00.000Z",
        "end": "2018-12-11T13:00:00.000Z",
        "picture": null,
        "location_name": "The cee spot",
        "show_attendees": 1,
        "location_street": "Lange straatnaam",
        "location_number": "121",
        "location_number_suffix": "",
        "location_postalcode": "7216JK",
        "location_city": "Enschede",
        "participants": [
            {
                "username": "hubert",
                "id": 17,
                "first_name": "Hubert",
                "insertions": "",
                "last_name": "Nijmeijer"
            }
        ]
    }
}
```
When something goes wrong:
```
{
    "success": false,
    "message": "Failed to get event"
}
```