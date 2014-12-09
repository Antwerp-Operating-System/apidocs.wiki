# user
Get information of the current user

## Reading
HTTPS
```
GET /api/user/0.0.1/me HTTP/1.1
Host: services.antwerpen.be
```

Result example
```
{
  "data": {
    "success": true,
    "data": {
      "id": "53e0bf43aba8b72a358b45b0",
      "first_name": "Marty",
      "last_name": "McFly",
      "avatarUrl": "http://ionicframework.com/img/docs/mcfly.jpg"
    }
  }
}
```

name | description | type
------------- | ------------- | -------------
success | true if call succeeded , false otherwise | boolean
id | unique id for this user, you can use this as an external reference to this user | string
first_name | the user's first name | string
last_name | the user's last name | string
avatarUrl | if set , returns the URL of the user's avatar picture | string

