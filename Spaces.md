## Get settings

Method
```
GET
```
URL
```
API_URL/api/spaces
```

### Data returned

Failed to get spaces
```
{
    "success": true,
    "data": "Failed to get spaces"
}
```
Got spaces
```
{
    "success": true,
    "data": [
        {
            "id": 6,
            "title": "Groene kamer",
            "description": "Heel erg groen",
            "short_description": "super groen",
            "capacity": 12,
            "costs": "300 / period",
            "targets": "Bla,blabla,bla",
            "facilities": "Wifi"
        }
    ]
}
```

***

## Get spaces by id

Method
```
GET
```
URL
```
API_URL/api/spaces/:space_id
```

### Data returned
