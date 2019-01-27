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

***

## Update user companies

Method
```
POST
```
URL
```
API_URL/api/users/companies
```
Headers
```
Content-Type: application/x-www-form-urlencoded,
x-access-token: YOUR_API_TOKEN
```

Body
```
{
    "companies": [
        {
            "id":-1,
            "company_id":0,
            "role":"Programmer"
        }
    ],
    "deleted": [
        {
            "id":18,
            "company_id":0,
            "name":"The CeeSpot",
            "description":null,
            "role":"Junior deve"
         }
    ]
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
Failed to insert and update and delete user company roles 
```
{
    "success": true,
    "data": "Successfully updated the company roles of your user account"
}
```
Failed to delete company roles but successfully inserted/updated the user companies roles
```
{
    "success": false,
    "data": "Failed to delete company roles but succesfully updated of your user account"
}
```
Failed to insert/update user company roles but successfully deleted them
```
{
    "success": false,
    "data": "Failed to update/insert the company roles of your user account but successfully deleted any."
}
```
Failed to insert/update/delete company roles of user account
```
{
    "success": false,
    "data": "Failed to insert/update/delete company roles of your user account."
}
```

***

## Update user tags

Method
```
POST
```
URL
```
API_URL/api/users/tags
```
Headers
```
Content-Type: application/x-www-form-urlencoded,
x-access-token: YOUR_API_TOKEN
```

Body
```
{
    "user_tags":[
        {
            "id":-1,
            "tag_id":5,
            "description":"HTML5"
        }
    ],
    "deleted":[
        {
            "id":27,
            "tag_id":2,
            "description":"JavaScript"
        },
        {
            "id":24,
            "tag_id":1,
            "description":"PHP"
        }
    ]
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
Successfully updated user tags
```
{
    "success": true,
    "data": "Successfully updated your user account"
}
```
## Send recovery mail

Method
```
POST
```
URL
```
API_URL/api/user/recovery
```

Body
```
{
    email: "test@test.com"
}
```
### Data returned

Success
```
{
    success: true,
    data: 'Successfully send recovery mail!'
}
```
Wrong email
```
{
    success: false,
    data: 'No user found with this email!'
}
```
## Edit recovery password

Method
```
PUT
```
URL
```
API_URL/api/user/recovery
```

Body
```
{
    newPassword: "test",
    recoveryString: "loremipsum"

}
```
### Data returned

Success
```
{
    success: true,
    data: 'Successfully changed password!'
}
```
Wrong email
```
{
    success: false,
    data: 'No account recovery found!'
}
```
