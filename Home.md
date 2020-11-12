# WCI Walks

## General info
This web application is built with a Flask backend and communicates with a SQLite database.  
It uses the default Jinja2 templating engine along with HTML and CSS for the frontend.  
The dependencies are given in the requirements.txt file.

## App directory
The files roughly follow a Model-View-Controller pattern.  
The _models_ folder contains the database and database-related code.  
The _templates_ folder contains everything the user sees and related code.  
The _controllers_ folder contains URL routing and form handling.

## Website structure
There are two URL mounts for the two main sections of the website.
More details of each mount are given in the URL section of this wiki.

A user can sign up for an account, and then log in. Once logged in, they can access user-specific information.
Basic information is displayed on the main page.
