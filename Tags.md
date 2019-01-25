## Get tags users

Method
```
GET
```
URL
```
API_URL/api/tags/users
```

### Data returned

Failed to get user tags
```
{
    "success": false,
    "data": "Something went wrong getting user tags,
}
```
Got user tags
```
{
    "success": true,
    "data": [
        {
            "id": 1,
            "description": "PHP"
        },
        {
            "id": 2,
            "description": "JavaScript"
        },
        {
            "id": 5,
            "description": "HTML5"
        }
    ]
}
```

***

## Get tags companies

Method
```
GET
```
URL
```
API_URL/api/tags/companies
```

### Data returned

Failed to get company tags
```
{
    "success": false,
    "data": "Something went wrong getting company tags,
}
```
Got company tags
```
{
    "success": true,
    "data": [
        {
            "id": 1,
            "description": "Webdevelopment"
        },
        {
            "id": 2,
            "description": "Webdesign"
        },
        {
            "id": 3,
            "description": "Automotive"
        },
        {
            "id": 4,
            "description": "Healthcare"
        },
        {
            "id": 5,
            "description": "Community Hub"
        }
    ]
}
```

***

## Add tags

Method
```
POST
```
URL
```
API_URL/api/tags/add/:id

id:
0 = blogs
1 = users
2 = companies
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

|Key|Value|Type|OPTIONAL|
|-------------|:-------------:|:-----:|----:|
|description|description of tag|string|NO|

Send as
```
tag: {
    description: "adds"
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
    "authorised": false,
    "data": "You are not authorised to add a tag"
}
```
Failed to add tag
```
{
    "success": false,
    "data": "Failed to insert tag,
    "authorised": true
}
```
Successfully added tag
```
{
    "success": true,
    "data": QUERY_RETURN,
    "authorised": true
}
```

***

## Update tags

Method
```
PUT
```
URL
```
API_URL/api/tags/edit/:id

id:
0 = blogs
1 = users
2 = companies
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

|Key|Value|Type|OPTIONAL|
|-------------|:-------------:|:-----:|----:|
|id|id of tag|integer|NO|
|tag|description of tag|string|NO|

Send as
```
tag: {
    id: 1
    description: "Blabie"
}
```

Body 

|Key|Value|Type|OPTIONAL|
|-------------|:-------------:|:-----:|----:|
|id|id of tag|integer|NO|

Send as
```
tag: {
    id: 1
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
Failed to edit tag
```
{
    "success": false,
    "data": "Failed to change tag,
    "authorised": true
}
```
Successfully added tag
```
{
    "success": true,
    "data": "Successfully changed tag,
    "authorised": true
}
```

## Delete tags

Method
```
DELETE
```
URL
```
API_URL/api/tags/delete/:id

id:
0 = blogs
1 = users
2 = companies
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

|Key|Value|Type|OPTIONAL|
|-------------|:-------------:|:-----:|----:|
|tag|description of tag|string|NO|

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
Failed to delete tag
```
{
    "success": false,
    "data": "Failed to delete tag,
    "authorised": true
}
```
Successfully deleted tag
```
{
    "success": true,
    "data": "Successfully deleted tag,
    "authorised": true
}
```