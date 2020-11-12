# WCI Walks

## About this app
WCI Walks tracks the walkathon progress of students at WCI. It tracks individual as well as total progress.

Each student can sign up for an account, and then log in.
Once logged in, they can access user-specific information. This includes the distance they walked on different days, whether they're on the leaderboard, personal statistics, etc. They will also be able to input the distance they walk each day.

Basic information is displayed on the main page. This includes a leaderboard ranking the people who have walked the most over all time, as well as for any particular day.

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
