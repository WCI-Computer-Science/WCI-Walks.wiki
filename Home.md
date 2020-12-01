# WCI Walks

## About this app
WCI Walks tracks the walkathon progress of students at WCI. It tracks individual as well as total progress.

Each student can sign up for an account, and then log in.
Once logged in, they can access user-specific information. This includes the distance they walked on different days, whether they're on the leaderboard, personal statistics, etc. They will also be able to input the distance they walk each day and see other users' progress.

Basic information is displayed on the main page. This includes a leaderboard ranking the people who have walked the most all-time, as well as for the previous day.

## General info
This web application is built with a Flask backend using the App Factory pattern.
It's deployed to Heroku and uses a Heroku PostgreSQL database.  
It uses the default Jinja2 templating engine along with HTML and CSS for the frontend.  

## App directory
The starting point of the app is in wsgi.py. 
The dependencies are given in requirements.txt.
The Python version is given in runtime.txt.
The commands necessary for Heroku are given in Procfile.


App related content is inside the application folder.
The files roughly follow a Model-View-Controller pattern.  
The _models_ folder contains database-related code and class implementations.  
The _templates_ folder contains everything the user sees and related code.  
The _controllers_ folder contains URL routing and form handling.

## Website structure
There are two Flask Blueprints for the two main sections of the website.
More details of each blueprint are given in the URL section of this wiki.
