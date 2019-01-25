## Contact mail

Method
```
POST
```
URL
```
API_URL/api/contact
```
Body

| Key| Value| Type | OPTIONAL |
| ------------- |:-------------:| :-----:|----:|
| name| Frank De jong|string|NO|
| phone| 0612345678|string|NO|
| message| message erfer|string|NO|
| subject| my subject|string|NO|
| to| email|string|NO|

### Data returned

Mail
```
{
    "success": true,
    "data": {
        mailSent: true
    }
}
```