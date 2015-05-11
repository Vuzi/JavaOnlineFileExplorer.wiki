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

```javascript
{
  "login" : "Vuzi",
  "password" : "1234"
}
```

#### Action
Login page, will try to login with the given credentials, and start the session for this user. Relative information of the connected user will be send back.

#### Response
The connected user.
```javascript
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
```javascript
{
    "error": false,
    "code": 200,
    "data": "You are now disconnected"
}
```

## Directories

### Directory content
#### Endpoint
* **URI** : /api/dir/{path}/? 
* **Method** : GET
* **Credentials** : user
* **Values** : None

#### Action
Will try to load a directory for the current user, usign the path in the URI. Note that the root directory will not have any name, nor any date or path.

#### Response
No particular data.
```javascript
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
* **URI** : /api/dir-id/{id}/? 
* **Method** : GET
* **Credentials** : user
* **Values** : None

#### Action
Will try to load a directory for the current user by its ID, usign the path in the URI. Note that the root directory will not have any name, nor any date or path.

#### Response
No particular data.
```javascript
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
* **URI** : /api/tree/?
* **Method** : GET
* **Credentials** : user
* **Values** : None

#### Action
Will display the current user tree of directories. Files will be omitted.

#### Response
The tree of all the user's directories.
```javascript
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
* **URI** : /api/dir/{path}/? 
* **Method** : POST
* **Credentials** : user
* **Values** :
 * action : 'create', 'delete' or 'rename'
 * name : The new name, only used for the 'rename' action

```javascript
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
```javascript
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
* **URI** : /api/dir/{path}/? 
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
* **Method** : PUT
* **Credentials** : user
* **Values** : None

#### Action
Will try to create the requested path. Note that the parent of the created directory must already exist.

#### Response
The modified directory. See the modification endpoint.

## Files
### File creation/upload
#### Endpoint
* **URI** : /api/file-bin/{path}/? 
* **Method** : POST
* **Credentials** : user
* **Values** : None

#### Action
Upload the given files into the directory used in the URI. The URI must exist.

#### Response
The uploaded files. In case of multiple upload, an array of the uploaded files is returned.

```javascript
{
    "UID": "553bb6d82d0a441d082af466",
    "name": "test2.jpg",
    "path": "/upload_test/",
    "creationDate": "2015-04-25T17:46:32Z",
    "modificationDate": "2015-04-25T17:46:32Z",
    "type": "image/jpeg",
    "size": 3033712,
    "parentUID": "553bb69d2d0a441d082af454"
}
```

### File information
#### Endpoint
* **URI** : /api/file/{path}/? 
* **Method** : GET
* **Credentials** : user
* **Values** : None

#### Action
Display the information for the selected file.

#### Response
The file informations.

```javascript
{
    "UID": "553bb6d82d0a441d082af466",
    "name": "test2.jpg",
    "path": "/upload_test/",
    "creationDate": "2015-04-25T17:46:32Z",
    "modificationDate": "2015-04-25T17:46:32Z",
    "type": "image/jpeg",
    "size": 3033712,
    "parentUID": "553bb69d2d0a441d082af454"
}
```

### File download
#### Endpoint
* **URI** : /api/file-bin/{path}/? 
* **Method** : GET
* **Credentials** : user
* **Values** : None

#### Action
Download the selected file.

#### Response
The file itself.

## Searh

### General search
#### Endpoint
* **URI** : /api/search/{path}/? 
* **Method** : GET, POST
* **Credentials** : user
* **Values** : 
 * search : The name to search (can be a regex)
 * element : directory|file|both The type of element to search. Default value is 'both'
 * recrusive : true|false If the search must be recursive, or not. Default if 'false'
 * order : name_asc|name_desc|size_asc|size_desc|none On which element sort the list. Default is 'none'

#### Action
Search in the provided directory the provided regex, using all the provided rules. Note that on directory, sorting by size have no effect.

#### Response
An array of results
```javascript
{
    "error": false,
    "code": 200,
    "data": [
        "UID": "552c4c182d0a440fb46077a0",
        "name": "A2",
        "edit": "2015-04-14T01:07:04Z",
        "creation": "2015-04-14T01:07:04Z",
        "path": "/test/",
        "directories": null
        "files": null
    ]
}
```
