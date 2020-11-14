# URL: /
## Router in _index.py_
### /
The / URL mount redirects to the main page. The main page contains the leaderboard that ranks the students, by total distance walked as well as distance walked any given day. This is available regardless of whether a user is logged in.

### /spectate
The /spectate URL mount allows a user to see other people's individual progress. It has the following behavior:
1. User is logged in:  
   The user will be able to navigate to their friends' progress.
2. User is not logged in:  
   The user will be redirected to /users/login.