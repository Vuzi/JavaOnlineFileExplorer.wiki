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
Java driver equivalent:
```

		MongoCollection<Document> collection = mongoClient.getCollection("users");
		
		BasicDBObject query = new BasicDBObject();
		query.put("login", new BasicDBObject("$regex", login).append("$options", "i"));
		query.put("password", password);
		
		Document d = collection.find(query).first();
```