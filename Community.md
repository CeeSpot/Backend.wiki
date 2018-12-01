## Getting a list of all users

METHOD
```
GET
```
URL
```
API_URL/api/users
```

### Data returned

When everything goes right:
```
{
    "success": true,
    "message": [
        {
            "id": 1,
            "email": "testuser@live.com",
            "prefix": "",
            "first_name": "Test",
            "insertions": null,
            "last_name": "User",
            "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Maecenas porta rutrum justo, nec molestie orci elementum non.",
            "address": "teststraat",
            "zipcode": "1234AK",
            "city": "Testdorp",
            "country": "Testcountry",
            "active": 1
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

***
## Getting a user profile

METHOD
```
GET
```
URL
```
API_URL/api/users/profile/USER_ID
```

### Data returned

When everything goes right:
```
{
    "success": true,
    "user": {
        "id": 6,
        "email": "123password@pass.com",
        "prefix": "Dhr",
        "first_name": "Albert",
        "insertions": null,
        "last_name": "Einstein",
        "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Maecenas porta rutrum justo, nec molestie orci elementum non.",
        "address": "Quicksilverstreet 15",
        "zipcode": "1238 AB",
        "city": "Goor",
        "country": "The Netherlands",
        "active": 0,
        "companies": [
            {
                "id": 0,
                "name": "The CeeSpot",
                "description": "A community like no other located in Enschede"
            }
        ]
    }
}
```
When no users found:
```
{
    "success": false,
    "message": "No users found"
}
```
When something goes wrong:
```
{
    "success": false,
    "message": "Something went wrong"
}
```
***
## Getting the logged in user profile

METHOD
```
GET
```
URL
```
API_URL/api/users/me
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
    "user": {
        "id": 6,
        "email": "123password@pass.com",
        "username": "waro123456",
        "prefix": "Dhr",
        "first_name": "Albert",
        "insertions": null,
        "last_name": "Einstein",
        "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Maecenas porta rutrum justo, nec molestie orci elementum non.",
        "address": "Quicksilverstreet 15",
        "zipcode": "1238 AB",
        "city": "Goor",
        "country": "The Netherlands",
        "active": 0,
        "companies": [
            {
                "id": 0,
                "name": "The CeeSpot",
                "description": "A community like no other located in Enschede"
            }
        ]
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
    "message": "Something went wrong"
}
```
