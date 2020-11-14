# URL /users
## Router in _userinfo.py_
### /
The /users page allows a user to access their daily progress, personal statistics, and a form to log distance walked. It has the following behavior:
1. User is logged in:  
The user will be able to access their personal profile.
2. User is not logged in:  
The user will be redirected to /users/login.

### /signup
The /users/signup page allows a user to sign up for a new account using their school email. The email must not already be in the database. It has the following behavior:
1. User successfully signs up:  
The user will be redirected to /users/login.
2. User fails to sign up:  
An error is displayed and the user stays on the page.

### /login
The /users/login page allows a user to log in to their account by entering their credentials. It has the following behavior:
1. User successfully logs in:  
The user will be redirected to /users.
2. User fails to log in:  
An error is displayed and the user stays on the page.

### /logout
The /users/logout page allows a user to log out of their account. It will log the user out of their account (resetting the cookie) and always redirects to the / home page.