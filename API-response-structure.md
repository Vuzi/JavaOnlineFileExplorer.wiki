## Structure
### JSON
The response will always have the same elements : 
```
{
    "error": false,
    "code": 200,
    "data": // depends on the request
}
```

* **error** : true if an error occurred, false otherwise
* **code** : the HTTP response code
* **data** : response data. In case of error, details about the error will be displayed here; otherwise requested information will be in the field

#### Example
```
{
    "error": false,
    "code": 200,
    "data": {
        "UID": "55183df6923cad0997b84d08",
        "login": "vuzi",
        "password": "1234",
        "credentials": [
            "user",
            "admin"
        ]
    }
}
```

```
{
    "error": true,
    "code": 403,
    "data": {
        "status": 403,
        "message": "Error : No user found with this login/password"
    }
}
```
