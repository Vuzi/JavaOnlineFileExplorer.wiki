## Login & logout

### Login
* **URI** : /api/login/?$ 
* **Method** : GET, POST
* **Credentials** : None
* **Values**
 * login : The user's login
 * password : The user's password

Login page, will try to login with the given credentials, and start the session for this user. Relative information of the connected user will be send back.

### Logout
* **URI** : /api/logout/?$ 
* **Method** : GET, POST
* **Credentials** : None
* **Values** : None

Logout page, will log out the user if this current user is connect. If not connected, no actions will be performed.

## Directories

### Directory content
* **URI** : /api/dir/(.*)/?$ 
* **Method** : GET
* **Credentials** : user
* **Values** : None

Will try to load a directory for the current user, usign the path in the URI. Note that the root directory will not have any name, nor any date or path.

### Directory content
* **URI** : /api/dir-id/(.*)/?$ 
* **Method** : GET
* **Credentials** : user
* **Values** : None

Will try to load a directory for the current user, usign the ID in the URI. Note that the root directory will not have any name, nor any date or path.

### Directory modification
* **URI** : /api/dir/(.*)/?$ 
* **Method** : POST
* **Credentials** : user
* **Values** :
 * action : 'create', 'delete' or 'rename'
 * name : The new name, only used for the 'rename' action

Will try to perform the selected action. None of those actions can be performed on the root directory.
* Create : Will try to create the requested path. Note that the parent of the created directory must already exist
* Delete : Will try to delete the requested path. Note that the directory must be empty to be deleted
* Rename : Will rename the requested path.