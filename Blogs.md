## Get blogs

Method
```
GET
```
URL
```
API_URL/api/blogs
```

### Data returned

Failing to get blogs
```
{
    "success": false,
    "data": "Failed to get blogs"
}
```
Failing to get blogs tags
```
{
    "success": false,
    "data": "Failed to get blogs tags"
}
```
Get blogs
```
{
    "success": true,
    "data": [
        {
            "id": 42,
            "title": "eeee",
            "description": "e",
            "body": "<p>aefea</p>",
            "picture": null,
            "author": null,
            "date_created": "2019-01-18T11:57:59.000Z",
            "tags": [
                {
                    "id": 5,
                    "blog_id": 42,
                    "description": "Startups"
                }
            ]
        },
        {
            etc
        }
    ]
}
```

***

## Get blogs tags

Method
```
GET
```
URL
```
API_URL/api/blogs/tags
```

### Data returned

Failing to get blogs tags
```
{
    "success": false,
    "data": "Failed to get blogs tags"
}
```
Get blogs tags
```
{
    "success": true,
    "data": [
        {
            "id": 2,
            "description": "Lifestyle"
        },
        {
            "id": 3,
            "description": "Work"
        },
        {
            "id": 4,
            "description": "Science"
        },
        {
            "id": 5,
            "description": "Startups"
        }
    ]
}
```

***

## Get blog by id

Method
```
GET
```
URL
```
API_URL/api/blogs/:blog_id
```

### Data returned

Failing to get blog
```
{
    "success": false,
    "data": "Failed to get blog"
}
```
Failing to get blogs tags
```
{
    "success": false,
    "data": "Failed to get blogs tags"
}
```
Got blog
```
{
    "success": true,
    "data": [
        {
            "id": 1,
            "title": "Wat Is Growth Marketing?",
            "description": "Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Aenean commodo ligula eget dolor. Aenean massa. Cum sociis natoque penatibus et magnis dis parturient montes, nascetur ridiculus mus.",
            "picture": "test",
            "author": "1",
            "body": "<p>Growth is een veel genoemd begrip binnen het bedrijfsleven. Vooral startups hebben belang bij snelle groei van hun nieuwe bedrijf. Begrippen zoals growth hacking, growth marketing en online marketing worden ingezet om snelle groei (growth) te bereiken.</p><p>\n</p><p><strong>Zoekmachine adverteren.</strong></p>",
            "date_created": "2019-01-09T22:37:58.000Z",
            "tags": [
                {
                    "id": 2,
                    "blog_id": 1,
                    "description": "Lifestyle"
                },
                {
                    "id": 1,
                    "blog_id": 1,
                    "description": null
                }
            ]
        }
    ]
}
```

***

## Add blog

Method
```
POST
```
URL
```
API_URL/api/blogs/add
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
| title| Title|string|NO|
| description| Description here|string|NO|
| body| body data in here|string|NO|
| tags| [{id:1},{id:2}]|JSON Object Array|YES|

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
Failed to add blog
```
{
    "success": false,
    "data": "Failed to make blog",
    "authorised": true
}
```
Failed to add blog tags
```
{
    "success": false,
    "data": "Failed to add blog tags",
    "authorised": true
}
```
Added blog
```
{
    "success": true,
    "data": {
        insertId: ID_HERE
    },
    "authorised": true
}
```

***

## Update blog

Method
```
PUT
```
URL
```
API_URL/api/blogs/update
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
| id| blog_id|integer|NO|
| title| Title|string|NO|
| description| Description here|string|NO|
| body| body data in here|string|NO|
| tags| [{id:1},{id:2}]|JSON Object Array|YES|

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
Failed to update blog
```
{
    "success": false,
    "data": "Failed to update blog",
    "authorised": true
}
```
Failed to update blog tags
```
{
    "success": false,
    "data": "Failed to update blog tags",
    "authorised": true
}
```
Updated blog
```
{
    "success": true,
    "data": "Successfully updated blog",
    "authorised": true
}
```
***

## Delete blog

Method
```
DELETE
```
URL
```
API_URL/api/blogs/delete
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
| id| blog_id|integer|NO|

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
Failed to delete blog
```
{
    "success": false,
    "data": "Failed to delete blog",
    "authorised": true
}
```
Failed to delete blog tags
```
{
    "success": false,
    "data": "Failed to delete blog tags",
    "authorised": true
}
```
Deleted blog
```
{
    "success": true,
    "data": "Successfully deleted blog",
    "authorised": true
}
```