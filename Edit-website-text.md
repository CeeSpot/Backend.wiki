## Get website text

Method
```
GET
```
URL
```
API_URL/api/text
```

### Data returned
Failed to get text
```
{
    "success": false,
    "data": "Failed to get text",
}
```
Got text
```
{
    "success": true,
    "data": [
        {
            "id": 1,
            "key": "about",
            "value_nl": "Over ons",
            "value_en": "About us"
        },
        {
            "id": 2,
            "key": "book_a_tour",
            "value_nl": "Boek een tour",
            "value_en": "Book a tour"
        },
        {
            "id": 3,
            "key": "community",
            "value_nl": "Hallo ik ben henk",
            "value_en": "Hello i'm henk"
        },
        {
            "id": 4,
            "key": "contact",
            "value_nl": "Contactformulier hier",
            "value_en": "Contactform here"
        },
        {
            "id": 5,
            "key": "our_story",
            "value_nl": "Dit is een verhaal",
            "value_en": "this is a story"
        },
        {
            "id": 6,
            "key": "partners",
            "value_nl": "Bekijk onze partners hierooo",
            "value_en": "Meet our partners"
        },
        {
            "id": 7,
            "key": "privacy",
            "value_nl": "Hier onze privacy policy",
            "value_en": "Here's our privacy policy"
        },
        {
            "id": 8,
            "key": "spaces",
            "value_nl": "Hier onze ruimtes boi",
            "value_en": "Here our spaces boi"
        }
    ]
}
```

***

## Get text by key

Method
```
GET
```
URL
```
API_URL/api/text/:text_id
```

### Data returned
Failed to get text
```
{
    "success": false,
    "data": "Failed to get text"
}
```
Got text
```
{
    "success": true,
    "data": [
        {
            "id": 1,
            "key": "about",
            "value_nl": "<p>Over ons</p>",
            "value_en": "<p>About us</p>"
        }
    ]
}
```

***

## Update website text

Method
```
PUT
```
URL
```
API_URL/api/text/edit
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
|key|text key of the text|integer|NO|
|value_nl| value of the text in dutch|string|YES|
|value_en|value of the text in English|string|YES|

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
Failed to edit text
```
{
    "success": false
    "data": "Something went wrong"
}
```
Successfully edited text
```
{
    "success": true
    "data": QUERY_RETURN
}
```