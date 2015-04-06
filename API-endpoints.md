## Login & logout

### Login
* **URI** : /api/login/?$ 
* **Method** : GET, POST
* **Credentials** : None
* **Values** 
* * login : The user's login
* * password : The user's password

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

Will try to load a directory for the current user, usign the path in the URI.

### Directory content
* **URI** : /api/dir-id/(.*)/?$ 
* **Method** : GET
* **Credentials** : user
* **Values** : None

Will try to load a directory for the current user, usign the ID in the URI.
