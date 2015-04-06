## Users

Users are stored in the document "users".

### Structure
```json
{ 
  "_id" : ObjectId,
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
```javascript
db.users.findOne({ login: /^vUzI$/i, password: "1234"})
```
**Java driver equivalent:**
```java
MongoCollection<Document> collection = mongoClient.getCollection("users");

BasicDBObject query = new BasicDBObject();
query.put("login", new BasicDBObject("$regex", login).append("$options", "i"));
query.put("password", password);

Document d = collection.find(query).first();
```

## Directories

Directories are stored in the document "directories". The main difficulty with directories is to handle the recursive nature of directory structures, and this perfect mongoDb's tutorial have been used : http://docs.mongodb.org/manual/tutorial/model-tree-structures/ . Here, the materialized path technique have been used.

### Structure
```json
{ 
  "_id" : ObjectId,
  "owner" : ObjectId,
  "name" : "directory_name",
  "path" : "/path/from/root/",
  "creation" : "2012-04-23T18:25:43.511Z",
  "edit" : "2012-04-23T18:25:43.511Z"
}
```

* **id** : Directory's ID
* **owner** : Owner's ID
* **name** : Directory's name
* **path** : Directory path form root, null if the directory is at the root directory
* **creation** : Creation date
* **edit** : Last edit date

### Requests
All the request are made with this directory structure and the previously loaded user as 'user' : 
```
     test
     /   \
    B     A
   /
  C
```
Creation requests : 
```javascript
db.directories.insert({ name : "test", path : null,       owner : user._id });
db.directories.insert({ name : "A",    path : "/test/",   owner : user._id });
db.directories.insert({ name : "B",    path : "/test/",   owner : user._id });
db.directories.insert({ name : "C",    path : "/test/B/", owner : user._id });
```

#### Get all the directories of an user
```javascript
db.directories.find({ owner : user._id });
```

#### Get the root directory content
```javascript
db.directories.find({ owner : me._id, path: null });
```

#### Get the content of a path
```javascript
db.directories.find({ owner : me._id, path: /^\/test\/$/ });
```
The regex here use '^' and '$' to ensure that the path match perfectly.

**Java driver equivalent:**
```java
MongoCollection<Document> collection = mongoClient.getCollection("directories");
ArrayList<Directory> directories = new ArrayList<Directory>();

BasicDBObject query = new BasicDBObject();

if(dir.name == null)
	query.put("path", null);
else if(dir.path == null)
	query.put("path","/" + dir.name + "/");
else
	query.put("path", dir.path + dir.name + "/");
query.put("owner", new ObjectId(u.UID));

for(Document d : collection.find(query)) {
	directories.add(new Directory(d));
}

return directories.toArray(new Directory[0]);
```

#### Check if a path exist (other than null) and get its infos
Because even if the directory 'C' is empty, it still exist

```javascript
db.directories.findOne({ owner : me._id, path: /^\/test\/B\/$/, name : "C" });
```

The only way is to test the parent directory with the file we are looking for.
Note that this will still work with root directories : 

```
db.directories.findOne({ owner : me._id, path: null, name : "test" });
```
**Java driver equivalent:**
```java
MongoCollection<Document> collection = mongoClient.getCollection("directories");
String dir = paths.remove(paths.size() - 1);

BasicDBObject query = new BasicDBObject();
query.put("owner", new ObjectId(u.UID));
query.put("name", dir);

if(paths.isEmpty()) {
	query.put("path", null);
} else {
	String path = "^/" + String.join("/", paths) + "/$";
	query.put("path", new BasicDBObject("$regex", path));
}

Document d = collection.find(query).first();

if(d == null)
	return null;
else
	return new Directory(d);
```

#### Rename a directory
Because of our database structure, we'll need to proceed in two step. The first step is to rename our current directory, and the second step to rename every directory the are contained by the renamed directory.
And, since there is no new things on the database side, only the Java side is needed:

**Java driver equivalent:**

Rename our current directory : 
```java
BasicDBObject query = new BasicDBObject();
query.put("_id", new ObjectId(d.UID));
		
BasicDBObject update = new BasicDBObject();
update.append("$set", new BasicDBObject().append("name", newName));
		
collection.updateOne(query, update);
```

And the second step is to update every path containing our directory path : 

```java

// Update paths
query = new BasicDBObject();
query.put("owner", new ObjectId(u.UID));

if(d.getPathList().size() > 0) {
	String pathRegex = "^/" + String.join("/", d.getPathList()) + "/" + d.name + "/";
	query.put("path", new BasicDBObject("$regex", pathRegex));
} else {
	String pathRegex = "^/" + d.name + "/";
	query.put("path", new BasicDBObject("$regex", pathRegex));
}

for(Document doc : collection.find(query)) {
	query = new BasicDBObject();
	query.put("_id", doc.getObjectId("_id"));
	
	update = new BasicDBObject();
	update.append("$set", new BasicDBObject().append("path", newPath + doc.getString("path").substring(oldPath.length())));

	collection.updateOne(query, update);
}
```