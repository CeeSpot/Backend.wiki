## Get social media sites

Method
```
GET
```
URL
```
API_URL/api/socialmedia
```

### Data returned

Failed to get social media sites
```
{
    "success": false,
    "data": []
}
```
Successfully got social media sites
```
{
    "success": true,
    "data": [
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
    ]
}
```

***

## Add social media sites

Method
```
POST
```
URL
```
API_URL/api/socialmedia
```
Headers
```
Content-Type: application/x-www-form-urlencoded,
x-access-token: YOUR_API_TOKEN
```
Prerequisite
```
Your logged in user must be of type ADMIN
```

Body

| Key| Value| Type | OPTIONAL |
| ------------- |:-------------:| :-----:|----:|
| site| site name (in fontawesome form)|string|NO|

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
    "data": "You are not authorized to use this function"
}
```
Failed to add new site
```
{
    "success": false,
    "data": "Failed to insert new site"
}
```
Successfully added new site
```
{
    "success": false,
    "data": "Successfully inserted new social media site"
}
```

***

## Change social media sites for resource (user, companies and event)

Method
```
POST
```
URL
```
API_URL/api/socialmedia/resource
```
Headers
```
Content-Type: application/x-www-form-urlencoded,
x-access-token: YOUR_API_TOKEN
```

Body
```
{  
   "resource_id":5,
   "social_media_resource_sites":[  
      {  
         "social_media_id":1,
         "resource_id":5,
         "url":"warobusinessw",
         "site":"twitter"
      },
      {  
         "social_media_id":3,
         "resource_id":5,
         "url":"world_record_eg",
         "site":"instagram"
      }
   ],
   "sites":[  
      {  
         "id":2,
         "site":"facebook",
         "url":"yk"
      },
      {  
         "id":4,
         "site":"linkedin",
         "url":"sdfsdaf"
      }
   ],
   "type":1,
   "website":"rthhhdhhg"
}

type:
1 = user
2 = company
3 = event (not implemented)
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
Not correct type
```
{
    "success": false,
    "data": "Incorrect type given"
}
```
Changed socials
```
{
    "success": true,
    "errors": [
        ANY ERRORS HERE
    ],
    "insertedRecords": AMOUNT_OF_INSERTED_RECORDS,
    "updatedRecords": AMOUNT_OF_UPDATED_RECORDS,
    "token": API_TOKEN
}
```