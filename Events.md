## Getting a list of all events when not authenticated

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
    "data": [
        {
            "id": 1,
            "title": "Test",
            "description": "Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Aenean commodo ligula eget dolor. Aenean massa. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus.",
            "start": "2018-12-12T08:00:00.000Z",
            "end": "2018-12-12T12:00:00.000Z",
            "picture": null,
            "location_name": "ertbrt",
            "show_attendees": 1,
            "location_address": "bretbsv",
            "location_postalcode": "brss",
            "location_city": "bsrb",
            "approved": 1 
        },
        {
             another event object, and so on
        }
    ]
}
```
Failed to get events
```
{
    "success": false,
    "data": "Failed to get events.
}
```

***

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
    "data": [
        {
            "id": 1,
            "title": "Test",
            "description": "Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Aenean commodo ligula eget dolor. Aenean massa. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus.",
            "start": "2018-12-12T08:00:00.000Z",
            "end": "2018-12-12T12:00:00.000Z",
            "picture": null,
            "color": "#00FF00",
            "attend": true,
            "location_name": "ertbrt",
            "show_attendees": 1,
            "location_address": "bretbsv",
            "location_postalcode": "brss",
            "location_city": "bsrb",
            "approved": 1 
        },
        {
             another event object, and so on
        }
    ]
}
```
Failed to get events
```
{
    "success": false,
    "data": "Failed to get events.
}
```
Failed to get user events
```
{
    "success": false,
    "data": "Failed to get user events.
}
```

***

## Get upcoming events

METHOD
```
GET
```
URL
```
API_URL/api/events/upcoming
```

### Data returned

When everything goes right:
```
{
    "success": true,
    "data": [
        {
            "id": 24,
            "title": "Prakkielicious",
            "category": "Hackathon",
            "description": "Dikke vette party op de 4e geak",
            "small_description": "Hoppaaaa",
            "start": "2019-02-01T11:47:00.000Z",
            "end": "2019-02-01T13:47:00.000Z",
            "picture": null,
            "location_name": "Saxion",
            "show_attendees": 1,
            "location_address": "Trompstraat 44",
            "location_postalcode": "7514KJ",
            "location_city": "Enschede",
            "approved": 1
        },
        {
             another event object, and so on
        }
    ]
}
```
Failed to get events
```
{
    "success": false,
    "data": "Failed to get events.
}
```

***

## Get event categories

METHOD
```
GET
```
URL
```
API_URL/api/events/categories
```

### Data returned

When everything goes right:
```
{
    "success": true,
    "data": [
        {
            "ID": 2,
            "text": "Hackathon",
            "value": "Hackathon"
        },
        {
            "ID": 1,
            "text": "Network",
            "value": "Network"
        }
    ]
}
```
Failed to get event categories
```
{
    "success": false,
    "data": "Failed to get event categories".
}
```

***

## Get all events ical export

METHOD
```
GET
```
URL
```
API_URL/api/ical/events
```

### Data returned

When everything goes right:
```
A file should start downloading
```
Failed to create ical export
```
status: 400
data: 'failed to get ical'
```

***

## Get event ical export

METHOD
```
GET
```
URL
```
API_URL/api/ical/events/:event_id
```

### Data returned

When everything goes right:
```
A file should start downloading
```
Failed to create ical export
```
status: 400
data: 'failed to get ical'
```

***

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
Successfully added user to event
```
{
    "success": true,
    "data": QUERY_RETURN
}
```
Failed to assign user to event
```
{
    "success": false,
    "data": "Failed to assign you to this event!"
}
```

***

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
    "data": "Successfully removed from the event"
}
```
No token provided:
```
{
    "success": false,
    "auth": false,
    "data": "No token provided."
}
```
Failed to authenticate:
```
{
    "success": false,
    "auth": false,
    "data": "Failed to authenticate token."
}
```
Failed to remove from event
```
{
    "success": true,
    "message": "Failed to remove from the event"
}
```

***

## Add a new event

METHOD
```
POST
```
URL
```
API_URL/api/events/add
```
Headers
```
Content-Type: application/x-www-form-urlencoded
x-access-token: YOUR_JSON_WEBTOKEN
```
Prerequisite
```
Your logged in user must be of type ADMIN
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

Send as
```
event: {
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
Failed to add event
```
{
    "success": true,
    "authorised:": true,
    "data": "Failed to add event"
}
```
Successfully inserted event
```
{
    "success": true,
    "authorised:": true,
    "data": "Successfully added your event"
}
```

***

## Delete a event

METHOD
```
DELETE
```
URL
```
API_URL/api/events/delete
```
Headers
```
Content-Type: application/x-www-form-urlencoded
x-access-token: YOUR_JSON_WEBTOKEN
```
Prerequisite
```
Your logged in user must be of type ADMIN
```

Body

| Key| Value| Type | OPTIONAL |
| ------------- |:-------------:| :-----:|----:|
| event_id| ID_TO_REMOVE | integer| NO |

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
Failed to delete the event
```
{
    "success": false,
    "authorised": false,
    "data": "Failed to remove the event"
}
```
Successfully removed the event
```
{
    "success": false,
    "authorised": false,
    "event_id": REMOVED EVENT ID
}
```

***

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
x-access-token: YOUR_JSON_WEBTOKEN
```
Prerequisite
```
Your logged in user must be of type ADMIN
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

Send as
```
event: {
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
When a event is successfully updated:
```
{
    "success": true,
    "data": "Successfully updated event."
}
```
When anything else goes wrong
```
{
    "success": false,
    "data": "Failed to update event."
}
```

***

## Getting one event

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
    "data": {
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
    "data": "Failed to get event"
}
```

## Getting a list of all event requests when authenticated as admin

METHOD
```
GET
```
URL
```
API_URL/api/events/requests
```
Headers
```
Content-Type: application/x-www-form-urlencoded
x-access-token: YOUR_JSON_WEBTOKEN
```

### Data returned

When everything goes right:
```
{
    "success": true,
    "data": [
        {
            "id": 1,
            "title": "Test",
            "description": "Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Aenean commodo ligula eget dolor. Aenean massa. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus.",
            "start": "2018-12-12T08:00:00.000Z",
            "end": "2018-12-12T12:00:00.000Z",
            "picture": null,
            "location_name": "ertbrt",
            "show_attendees": 1,
            "location_address": "bretbsv",
            "location_postalcode": "brss",
            "location_city": "bsrb",
            "approved": 1 
        },
        {
             another event object, and so on
        }
    ]
}
```
Failed to get events
```
{
    "success": false,
    "data": "Failed to get events.
}
```
No token provided:
```
{
    "success": false,
    "auth": false,
    "data": "No token provided."
}
```
Failed to authenticate:
```
{
    "success": false,
    "auth": false,
    "data": "Failed to authenticate token."
}
```


## Approve event

Method
```
PUT
```
URL
```
API_URL/api/events/requests/state/:event_id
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
    "data": "Failed to update request state.",
    "authorised": true
}
```
Updated space reservation
```
{
    "success": true,
    "data": "Successfully updated request state.",
    "authorised": true
}
```