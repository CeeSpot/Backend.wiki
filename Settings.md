## Register
To register a `GUEST` user, use the following settings

Method
```
POST
```
URL
```
API_URL/api/settings
```

### Data returned

When something goes wrong
```
{
    "success": true,
    "data": "Failed to get settings",
    "authorised": true
}
```
When data gets returned
```
{
    "success": true,
    "data": [
        {
            "id": 1,
            "name": "Blogs",
            "is_on": 1
        }
    ],
    "authorised": true
}
```