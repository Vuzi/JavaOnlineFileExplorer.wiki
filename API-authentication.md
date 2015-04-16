## Cookie
You can use session and cookie with the API, using the ```api/login``` and ```api/logout``` endpoints. See the endpoints documentation for more information.

The cookie must be sent with each request, as usual with cookie session systems.

## Basic Auth
You can also use basic auth with this server. Simply provides in the header the *Authorization* line. For example, with vuzi:1234 : 

```
Authorization: Basic VlV6aToxMjM0
```

The request will be automatically run with the information of the provided user. Note that in case of error, either in header or user's information, the header will be ignored.