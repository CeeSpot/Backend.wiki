In order to authenticate with the API, we use JSON webtokens. For authentication we have 2 functions. One to register a user and one to authenticate to the API. 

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
Params:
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
    "data": "Username and password do not match"}
}
```
When a something goes wrong:
```
{
    "success": false,
    "data": "Failed to authenticate user"}
}
```