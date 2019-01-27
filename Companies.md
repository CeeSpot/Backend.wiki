## Get companies

Method
```
GET
```
URL
```
API_URL/api/companies
```

### Data returned

Failing to get companies
```
{
    "success": false,
    "data": "Failed to get companies"
}
```
Got companies
```
{
    "success": true,
    "data": [
        {
            "id": 0,
            "name": "The CeeSpot",
            "email": "s.klarenbeek@hotmail.com",
            "phone": "0611333548",
            "username": null,
            "address": null,
            "zipcode": null,
            "city": null,
            "country": null,
            "company_resource_roles": 1500,
            "description": null,
            "website": null
        },
        {
            etc
        }
    ]
}
```

***

## Get company by id

Method
```
GET
```
URL
```
API_URL/api/companies/company/:company_id
```

### Data returned

Failed to get company
```
{
    "success": false,
    "data": "Failed to get company"
}
```
Failed to get company employees
```
{
    "success": false,
    "data": "Failed to get employees for this company"
}
```
Failed to get company tags
```
{
    "success": false,
    "data": "Failed to get tags for this company"
}
```
Got company
```
{
    "success": true,
    "company": {
        "id": 1,
        "name": "CeeSpot",
        "email": "thaman663@gmail.com",
        "phone": "546356343564",
        "address": "vretb",
        "zipcode": "bretb",
        "city": "bgtbe",
        "country": "bgrtgertbr",
        "company_resource_roles": 1500,
        "description": "rtwegertrtgrtgrtvrsv",
        "website": null,
        "users": [
            {
                "id": 24,
                "name": "Admin Admin",
                "role": "ergrgefd"
            }
        ],
        "social_media_sites": [
            {
                "social_media_id": 5,
                "resource_id": 1,
                "url": "fief",
                "site": "github"
            },
            {
                "social_media_id": 6,
                "resource_id": 1,
                "url": "fief",
                "site": "medium"
            },
            {
                "social_media_id": 4,
                "resource_id": 1,
                "url": "sdafsa",
                "site": "linkedin"
            }
        ],
        "tags": []
    },
    "type": 2
}
```

***

## Get logged in company

Method
```
GET
```
URL
```
API_URL/api/companies/me
```
Headers
```
Content-Type: application/x-www-form-urlencoded
x-access-token: YOUR_JSON_WEBTOKEN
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
Failed to get company tags
```
{
    "success": false,
    "data": "Failed to get company tags"
}
```
Got profile
```
{
    "success": true,
    "company": {
        "id": 1,
        "name": "CeeSpot",
        "email": "thaman663@gmail.com",
        "phone": "546356343564",
        "username": "ceespot",
        "address": "vretb",
        "zipcode": "bretb",
        "city": "bgtbe",
        "country": "bgrtgertbr",
        "company_resource_roles": 1500,
        "description": "rtwegertrtgrtgrtvrsv",
        "website": null,
        "iat": 1548348276,
        "exp": 1548434676,
        "isCompany": true,
        "tags": [],
        "social_media_sites": [
            {
                "social_media_id": 5,
                "resource_id": 1,
                "url": "fief",
                "site": "github"
            },
            {
                "social_media_id": 6,
                "resource_id": 1,
                "url": "fief",
                "site": "medium"
            },
            {
                "social_media_id": 4,
                "resource_id": 1,
                "url": "sdafsa",
                "site": "linkedin"
            }
        ]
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
    "type": 2
}
```

***

## Update company account
Method
```
PUT
```
URL
```
API_URL/api/companies/update
```
Headers
```
Content-Type: application/x-www-form-urlencoded
x-access-token: YOUR_JSON_WEBTOKEN
```
Body

|Key|Value|Type|OPTIONAL|
|-------------|:-------------:|:-----:|----:|
|id|YOUR_ACCOUNT_ID|integer|NO|
|username|cee|integer|NO|
|email|example@me.com|string|YES|
|Name|Ceespot|string|YES|
|Country|Venezuela|string|YES|
|City|Caracas|string|YES|
|Address|Calle Del Topo 75|string|YES|
|Zipcode|7127123|string|YES|

Send it as
```
company: {
    body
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
    "data": "You are not authorised to update this account"
}
```
When something goes wrong getting the company:
```
{
    "success": false,
    "data": "Failed to authenticate company"
}
```
When the company doesnt exist
```
{
    "success": false,
    "data": "Username and password do not match"
}
```
When you updated the company as a logged in company
```
{
    "success": false,
    "token": YOUR_API_TOKEN
}
```
When you updated the company as an admin
```
{
    "success": false,
    "data": "Successfully updated this companies's information"
}
```
## Send recovery mail

Method
```
POST
```
URL
```
API_URL/api/company/recovery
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
    data: 'No company found with this email!'
}
```
## Edit recovery password

Method
```
PUT
```
URL
```
API_URL/api/company/recovery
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
    data: 'No company recovery found!'
}
```