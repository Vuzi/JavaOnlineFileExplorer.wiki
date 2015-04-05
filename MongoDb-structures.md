# Users

Users are stored in the document "users".

### Structure
```
{ 
  "_id" : ObjectId("..."),
  "login" : "vuzi",
  "password" : "1234",
  "credentials" : [ "user", "admin"] 
}
```

* **id** : User's ID
* **login** : User's login
* **password** : User's password, now in clear for tests purpose only
* **credentials** : Array of user's credentials, used to know which action who could do

### Requests
#### User login 
```
db.users.find({ login: /^vUzI$/i, password: "1234"})
```
