## General
All the data sent to the endpoints should be provided in JSON form in the request's body (raw). The only exception is files, which will make the server ignore JSON arguments provided.

## Login & logout

### Login
#### Endpoint
* **URI** : /api/login/?$ 
* **Method** : GET, POST
* **Credentials** : None
* **Values**
 * login : The user's login
 * password : The user's password

```
{
  "login" : "Vuzi",
  "password" : "1234"
}
```

#### Action
Login page, will try to login with the given credentials, and start the session for this user. Relative information of the connected user will be send back.

#### Response
The connected user.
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
### Logout
#### Endpoint
* **URI** : /api/logout/?$ 
* **Method** : GET, POST
* **Credentials** : None
* **Values** : None

#### Action
Logout page, will log out the user if this current user is connect. If not connected, no actions will be performed.

#### Response
No particular data.
```
{
    "error": false,
    "code": 200,
    "data": "You are now disconnected"
}
```

## Directories

### Directory content
#### Endpoint
* **URI** : /api/dir/(.*)/?$ 
* **Method** : GET
* **Credentials** : user
* **Values** : None

#### Action
Will try to load a directory for the current user, usign the path in the URI. Note that the root directory will not have any name, nor any date or path.

#### Response
No particular data.
```
{
    "error": false,
    "code": 200,
    "data": {
        "UID": "552c4c182d0a440fb46077a0",
        "name": "A2",
        "edit": "2015-04-14T01:07:04Z",
        "creation": "2015-04-14T01:07:04Z",
        "path": "/test/",
        "directories": [
            {
                "UID": "552c4c752d0a440fb46077a1",
                "name": "bonjour",
                "edit": "2015-04-14T01:08:37Z",
                "creation": "2015-04-14T01:08:37Z",
                "path": "/test/A2/",
                "directories": null,
                "files": null
            }
        ],
        "files": []
    }
}
```

### Directory content by ID
#### Endpoint
* **URI** : /api/dir-id/(.*)/?$ 
* **Method** : GET
* **Credentials** : user
* **Values** : None

#### Action
Will try to load a directory for the current user by its ID, usign the path in the URI. Note that the root directory will not have any name, nor any date or path.

#### Response
No particular data.
```
{
    "error": false,
    "code": 200,
    "data": {
        "UID": "552c4c182d0a440fb46077a0",
        "name": "A2",
        "edit": "2015-04-14T01:07:04Z",
        "creation": "2015-04-14T01:07:04Z",
        "path": "/test/",
        "directories": [
            {
                "UID": "552c4c752d0a440fb46077a1",
                "name": "bonjour",
                "edit": "2015-04-14T01:08:37Z",
                "creation": "2015-04-14T01:08:37Z",
                "path": "/test/A2/",
                "directories": null,
                "files": null
            }
        ],
        "files": []
    }
}
```

### Directory tree
#### Endpoint
* **URI** : /api/tree/?$ 
* **Method** : GET
* **Credentials** : user
* **Values** : None

#### Action
Will display the current user tree of directories. Files will be omitted.

#### Response
The tree of all the user's directories.
```
{
    "error": false,
    "code": 200,
    "data": {
        "UID": null,
        "name": null,
        "edit": null,
        "creation": null,
        "path": null,
        "directories": [
            {
                "UID": "552190efc5f1dc590f22408d",
                "name": "test",
                "edit": null,
                "creation": null,
                "path": null,
                "directories": [
                    {
                        "UID": "552190efc5f1dc590f22408f",
                        "name": "B",
                        "edit": null,
                        "creation": null,
                        "path": "/test/",
                        "directories": [
                            {
                                "UID": "552190f0c5f1dc590f224090",
                                "name": "C",
                                "edit": null,
                                "creation": null,
                                "path": "/test/B/",
                                "directories": [],
                                "files": null
                            }
                        ],
                        "files": null
                    },
                    {
                        "UID": "5522a0362d0a4420f8deb436",
                        "name": "1",
                        "edit": "2015-04-06T17:03:18Z",
                        "creation": "2015-04-06T17:03:18Z",
                        "path": "/test/",
                        "directories": [
                            {
                                "UID": "5522a4bd2d0a442ee01defaf",
                                "name": "1_1",
                                "edit": "2015-04-06T17:22:37Z",
                                "creation": "2015-04-06T17:22:37Z",
                                "path": "/test/1/",
                                "directories": [
                                    {
                                        "UID": "5522b4882d0a442ee0b5436b",
                                        "name": "4",
                                        "edit": "2015-04-06T18:30:00Z",
                                        "creation": "2015-04-06T18:30:00Z",
                                        "path": "/test/1/1_1/",
                                        "directories": [],
                                        "files": null
                                    }
                                ],
                                "files": null
                            },
                            {
                                "UID": "5522a8b12d0a442ee06d5315",
                                "name": "1_2",
                                "edit": "2015-04-06T17:39:29Z",
                                "creation": "2015-04-06T17:39:29Z",
                                "path": "/test/1/",
                                "directories": [],
                                "files": null
                            },
                            {
                                "UID": "5522c51c2d0a442118240401",
                                "name": "lélé_ô_à",
                                "edit": "2015-04-06T19:40:44Z",
                                "creation": "2015-04-06T19:40:44Z",
                                "path": "/test/1/",
                                "directories": [],
                                "files": null
                            }
                        ],
                        "files": null
                    },
                    {
                        "UID": "552c4c182d0a440fb46077a0",
                        "name": "A2",
                        "edit": "2015-04-14T01:07:04Z",
                        "creation": "2015-04-14T01:07:04Z",
                        "path": "/test/",
                        "directories": [
                            {
                                "UID": "552c4c752d0a440fb46077a1",
                                "name": "bonjour",
                                "edit": "2015-04-14T01:08:37Z",
                                "creation": "2015-04-14T01:08:37Z",
                                "path": "/test/A2/",
                                "directories": [],
                                "files": null
                            }
                        ],
                        "files": null
                    }
                ],
                "files": null
            }
        ],
        "files": null
    }
}
```

### Directory modification
#### Endpoint
* **URI** : /api/dir/(.*)/?$ 
* **Method** : POST
* **Credentials** : user
* **Values** :
 * action : 'create', 'delete' or 'rename'
 * name : The new name, only used for the 'rename' action

```
{
  "action " : "rename",
  "name " : "hello"
}
```

#### Action
Will try to perform the selected action. None of those actions can be performed on the root directory.
* Create : Will try to create the requested path. Note that the parent of the created directory must already exist.
* Delete : Will try to delete the requested path. Note that the directory must be empty to be deleted.
* Rename : Will rename the requested path.

#### Response
The modified directory, or the parent directory in case of deletion.
```
{
    "error": false,
    "code": 200,
    "data": {
        "UID": "552c4c182d0a440fb46077a0",
        "name": "A2",
        "edit": "2015-04-14T01:07:04Z",
        "creation": "2015-04-14T01:07:04Z",
        "path": "/test/",
        "directories": [
            {
                "UID": "552c4c752d0a440fb46077a1",
                "name": "hello",
                "edit": "2015-04-14T01:08:37Z",
                "creation": "2015-04-14T01:08:37Z",
                "path": "/test/A2/",
                "directories": null,
                "files": null
            }
        ],
        "files": []
    }
}
```

### Directory deletion
#### Endpoint
* **URI** : /api/dir/(.*)/?$ 
* **Method** : DELETE
* **Credentials** : user
* **Values** : None

#### Action
Will try to delete the requested path. Note that the directory must be empty to be deleted.

#### Response
The parent directory. See the modification endpoint.

### Directory creation
#### Endpoint
* **URI** : /api/dir/(.*)/?$ 
* **Method** : DELETE
* **Credentials** : user
* **Values** : None

#### Action
Will try to create the requested path. Note that the parent of the created directory must already exist.

#### Response
The modified directory. See the modification endpoint.