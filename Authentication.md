In order to authenticate with the API, we use JSON webtokens.

The backend knows several `user roles` in order to identify what a user has access to. These roles are the following

* GUEST user
* COMPANY
* FELLOW
* PARTNER
* STANDARD user
* ADMIN

***

## Register
To register a `GUEST` user, use the following settings

Method
```
POST
```
URL
```
API_URL/api/users/register
```
Headers
```
Content-Type: application/x-www-form-urlencoded
```
BODY

| Key| Value| Type | OPTIONAL |
| ------------- |:-------------:| :-----:|----:|
| email      | example@me.com | string| NO |
| username      | exampleusername|string|NO|
| password | examplepassword|string|NO|
| firstname| Foo|string|NO|
| insertions| x|string|YES|
| lastname| Bar|string|NO|
| company_id| 0|int|YES|

### Data returned

When a user is successfully registered:
```
{
    "success": true,
    "data": "Successfully created your account"
}
```
When a username already exists:
```
{
    "success": false,
    "data": "Username already exists"
}
```
When a user can't be assigned to a role
```
{
    "success": false,
    "data": "Failed to assign a user to a user role"
}
```
When anything else goes wrong
```
{
    "success": false,
    "data": "Failed to insert user"
}
```

***

## Register a company account

Method
```
POST
```
URL
```
API_URL/api/companies/register
```
Headers
```
Content-Type: application/x-www-form-urlencoded
x-access-token: YOUR_JSON_WEBTOKEN
```
Prerequesite
```
Your logged in user must be at least of type FELLOW, PARTNER, VERIFIED or ADMIN
```
Body

| Key| Value| Type | OPTIONAL |
| ------------- |:-------------:| :-----:|----:|
| email      | example@me.com | string| NO |
| username      | exampleusername|string|NO|
| password | examplepassword|string|NO|
| Name| Ceespot|string|NO|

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
Company username already exists
```
{
    "success": false,
    "data": "Company username already exists"
}
```
Company inserted correctly
```
{
    "success": true,
    "data": "Successfully added your company account"
}
```
Anything else goes wrong
```
{
    "success": true,
    "data": "Something went wrong"
}
```

***

## Authentication
To authenticate a user with the backend use the following settings.

Method
```
POST
```
URL
```
API_URL/api/auth/authenticate/:type
```
```
type: User is 1, Company is 2
```
Headers
```
Content-Type: application/x-www-form-urlencoded
```
BODY

| Key| Value| Type | OPTIONAL |
| ------------- |:-------------:| :-----:|----:|
| username      | exampleusername|string|NO|
| password | examplepassword|string|NO|

### Data returned

When a user/company is successfully authenticated:
```
{
    "success": true,
    "token": TOKEN_RETURNED_HERE_IN_STRING_FORMAT
}
```
When a user/company enters the wrong credentials:
```
{
    "success": false,
    "data": "Username and password do not match"
}
```
When something goes wrong:
```
{
    "success": false,
    "data": "Failed to authenticate user"
}
```

***

## Change company/user password

Method
```
PUT
```
URL
```
API_URL/api/auth/changepassword/:type
```
```
type: User is 1, Company is 2
```
Headers
```
Content-Type: application/x-www-form-urlencoded
x-access-token: YOUR_JSON_WEBTOKEN
```
Body

| Key| Value| Type | OPTIONAL |
| ------------- |:-------------:| :-----:|----:|
| password | examplepassword|string|NO|
| newPassword| newExamplePassword|string|NO|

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
Query to find users/companies failed
```
{
    "success": false,
    "data": "Failed to authenticate user/company"
}
```
User/company doesnt exist
```
{
    "success": false,
    "data": "Username and password do not match"
}
```
Error occured during password checked
```
{
    "success": true,
    "data": ERROR_THAT_HAPPENED
}
```
Original password is incorrect
```
{
    "success": true,
    "data": "Original password is incorrect"
}
```
Password succesfully updated when logged in yourself (new token generation)
```
{
    "success": true,
    "token": NEW_API_TOKEN
}
```
Password updated as an admin
```
{
    "success": true,
    "data": "Successfully updated this user's/company's information"
}
```

***

## Check if someone is logged in (in the backend)
To check if someone is logged in

Method
```
GET
```
URL
```
API_URL/api/auth/users/isLoggedIn
```
Headers
```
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
When a user/company is logged in
```
{
    "success": false,
    "authorised": true
}
```

***

## Check if an admin is logged in (in the backend)
To check if an admin is logged in

Method
```
GET
```
URL
```
API_URL/api/auth/users/isAdmin
```
Headers
```
x-access-token: YOUR_API_TOKEN
```
Prerequesite
```
Your logged in user must be at least of type ADMIN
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
When an admin is logged in
```
{
    "success": false,
    "authorised": true
}
```
When an admin is not logged in
```
{
    "success": false,
    "authorised": false
}
```

***

## Check if you can book a space

Method
```
GET
```
URL
```
API_URL/api/auth/bookings/spaces/noconfirm
```
Headers
```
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
When a user can book a space without confirmation
```
{
    "success": false,
    "authorised": true,
    "allowed": true,
    "noconfirm": true
}
```
When a user can book a space with confirmation
```
{
    "success": false,
    "authorised": true,                
    "allowed": true,
    "noconfirm": false
}
```
When a user can't book a space
```
{
    "success": false,
    "authorised": false,                    
    "allowed": false,
    "noconfirm": false
}
```

***

## Check if you can book an event

Method
```
GET
```
URL
```
API_URL/api/auth/bookings/events/noconfirm
```
Headers
```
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
When a user can book an event without confirmation
```
{
    "success": false,
    "authorised": true,
    "allowed": true,
    "noconfirm": true
}
```
When a user can book an event with confirmation
```
{
    "success": true,
    "authorised": true,                
    "allowed": true,
    "noconfirm": false
}
```
When a user can't book an event
```
{
    "success": false,
    "authorised": false,                    
    "allowed": false,
    "noconfirm": false
}
```

***

## Check if you can make a company page

Method
```
GET
```
URL
```
API_URL/api/auth/companies/cancreateaccount
```
Headers
```
x-access-token: YOUR_API_TOKEN
```
Prerequesite
```
Your logged in user must be at least of type FELLOW, PARTNER, VERIFIED or ADMIN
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
When a user can make a company page
```
{
    "success": false,
    "authorised": true
}
```
When a user can't make a company page
```
{
    "success": true,
    "authorised": true
}
```

***

## Get user roles

Method
```
GET
```
URL
```
API_URL/api/auth/users/roles
```
Headers
```
Content-Type: application/x-www-form-urlencoded
x-access-token: YOUR_JSON_WEBTOKEN
```
Prerequesite
```
Your logged in user must be at least of type ADMIN
```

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
Failed to get roles
```
{
    "success": false,
    "authorised": true
    "data": "Something went wrong getting user roles"
}
```
Got roles
```
{
    "success": true,
    "authorised": true,
    "data": [
        {
            "id": 1000,
            "name": "guest user"
        },
        {
            "id": 2000,
            "name": "fellow"
        },
        {
            "id": 3000,
            "name": "partner"
        },
        {
            "id": 4000,
            "name": "standard user"
        },
        {
            "id": 5000,
            "name": "admin"
        }
    ]
}
```

***

## Update

Method
```
PUT
```
URL
```
API_URL/api/auth/users/roles
```
Headers
```
Content-Type: application/x-www-form-urlencoded
x-access-token: YOUR_JSON_WEBTOKEN
```
Prerequesite
```
Your logged in user must be at least of type ADMIN
```
Body

| Key| Value| Type | OPTIONAL |
| ------------- |:-------------:| :-----:|----:|
| id| USER_ID_HERE| integer| NO |
| role| role provided by get roles|integer|NO|

Send as 
```
data: {
    body
}
```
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
Failed to update roles
```
{
    "success": false,
    "authorised": true
    "data": "Something went wrong updating the user role"
}
```
Updated role
```
{
    "success": true,
    "authorised": true,
    "data": "Successfully updated user role"
}
```