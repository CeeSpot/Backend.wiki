## Get users

Method
```
GET
```
URL
```
API_URL/api/users
```

### Data returned

Failed to get users
```
{
    "success": true,
    "data": "Failed to get spaces"
}
```
Got users
```
{
    "success": true,
    "data": [
        {
            "id": 2,
            "email": "password@pass.com",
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
            "phone": null,
            "birthdate": null,
            "website": null,
            "mailVis": 1,
            "addressVis": 1,
            "birthdateVis": 1,
            "tags": []
        },
        {
            and so on
        }
    ]
}
```

***

## Get user profile

Method
```
GET
```
URL
```
API_URL/api/users/profile/:userId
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
No user found
```
{
    "success": false,
    "data": "No users found."
}
```
Failed to get companies
```
{
    "success": false,
    "data": "Failed to get companies."
}
```
Got user
```
{
    "success": true,
    "user": {
        "id": 2,
        "email": "password@pass.com",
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
        "phone": null,
        "birthdate": null,
        "website": null,
        "mailVis": 1,
        "addressVis": 1,
        "birthdateVis": 1,
        "social_media_sites": [],
        "tags": []
    }
}
```
Something else went wrong
```
{
    "success": false,
    "data": "Something went wrong"
}
```

***

## Get MY user profile

Method
```
GET
```
URL
```
API_URL/api/users/profile/:userId
```
Headers
```
Content-Type: application/x-www-form-urlencoded,
x-access-token: YOUR_API_TOKEN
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
Failed to get companies
```
{
    "success": false,
    "data": "Failed to get companies."
}
```
Got user
```
{
    "success": true,
    "user": {
        "id": 24,
        "email": "thaman663@gmail.com",
        "username": "Admin",
        "prefix": null,
        "first_name": "Admin",
        "insertions": "",
        "last_name": "Admin",
        "description": "btebrgfvtgkogjopierjfvrgbtyrg",
        "address": "rtereg",
        "zipcode": "4354tg4",
        "city": "grteh",
        "country": "ttrehrt",
        "active": 0,
        "phone": null,
        "birthdate": "2019-01-23T00:00:00.000Z",
        "website": null,
        "mailVis": false,
        "addressVis": true,
        "birthdateVis": true,
        "iat": 1548428726,
        "exp": 1548515126,
        "isGuestUser": false,
        "isFellow": false,
        "isPartner": false,
        "isStandardUser": false,
        "isAdmin": true,
        "companies": [
            {
                "id": 36,
                "company_id": 1,
                "name": "CeeSpot",
                "description": "rtwegertrtgrtgrtvrsv",
                "role": "ergrgefd"
            }
        ],
        "social_media_sites": [],
        "tags": []
    },
    "sites": [
        {
            "id": 1,
            "site": "twitter"
        },
        {
            "id": 2,
            "site": "facebook"
        },
        {
            "id": 3,
            "site": "instagram"
        },
        {
            "id": 4,
            "site": "linkedin"
        },
        {
            "id": 5,
            "site": "github"
        },
        {
            "id": 6,
            "site": "medium"
        }
    ],
    "type": 1
}
```

***

## Delete user

Method
```
DELETE
```
URL
```
API_URL/api/users/delete
```
Headers
```
Content-Type: application/x-www-form-urlencoded,
x-access-token: YOUR_API_TOKEN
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
Failed to delete user
```
{
    "success": false,
    "data": "Failed to delete user"
}
```
Successfully deleted user
```
{
    "success": false,
    "data": "Successfully deleted user"
}
```

***

## Update user

Method
```
PUT
```
URL
```
API_URL/api/users/update
```
Headers
```
Content-Type: application/x-www-form-urlencoded,
x-access-token: YOUR_API_TOKEN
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
Failed to delete user
```
{
    "success": false,
    "data": "Failed to delete user"
}
```
Failed to authenticate user
```
{
    "success": false,
    "data": "Failed to authenticate user"
}
```
Failed to get user
```
{
    "success": false,
    "data": "Username and password do not match"
}
```
Updated user (yourself)
```
{
    "success": false,
    "token": NEW_API_TOKEN
}
```
Updated user (admin)
```
{
    "success": false,
    "token": "Successfully updated this user's information"
}
```