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
             another user object, and so on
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