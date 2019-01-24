## Get blogs

Method
```
GET
```
URL
```
API_URL/api/blogs
```
Headers
```
Content-Type: application/x-www-form-urlencoded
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

## Get blogs

Method
```
GET
```
URL
```
API_URL/api/blogs
```
Headers
```
Content-Type: application/x-www-form-urlencoded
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