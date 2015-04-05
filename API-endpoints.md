## Login & logout

### Login
* **URI** : /api/login/?$ 
* **Method** : GET, POST
* **Credentials** : None
* **Values** : login, password

Login page, will try to login with the given credentials, and start the session for this user.

### Logout
* **URI** : /api/logout/?$ 
* **Method** : GET, POST
* **Credentials** : None
* **Values** : None

Logout page, will log out the user if this current user is connect. If not connected, no actions will be performed.

