## Get settings

Method
```
GET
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

***

## Update blog settings

Method
```
PUT
```
URL
```
API_URL/api/settings/toggleblog
```
Headers
```
Content-Type: application/x-www-form-urlencoded,
x-access-token: YOUR_API_TOKEN
```
BODY

| Key| Value| Type | OPTIONAL |
| ------------- |:-------------:| :-----:|----:|
| is_on| 1 or 0|integer|NO|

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
When blogs get failed to updated
```
{
    "success": true,
    "data": "Failed to toggle blog.",
    "authorised": true
}
```
When blogs get updated correctly
```
{
    "success": true,
    "data": "Successfully toggled blog active.",
    "authorised": true
}
```