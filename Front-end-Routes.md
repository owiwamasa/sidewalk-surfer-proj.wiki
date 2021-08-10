# Front-End Routes

1. Home Page ('/', 'GET')
* Map
* Feed of images/ videos from who you're following

2. Spot Page/ Home Page ('/spots/:id', 'GET' and 'POST')
* Feed of images/ videos for this spot 
* Preview of recent comments for each image/ video post
* Description
* Likes (BONUS FEATURE) 

3. Media Page ('/media/:id', 'GET', 'POST', 'PUT', and 'DELETE')
* Comments - ('/media/:id/comments/:id', 'GET', 'POST', 'PUT', and 'DELETE')
* Description

4. Profile Page ('/users/:id', 'GET')
* User's Images/ Videos
* Followers/ Following - ('/users/:id/followers', 'GET', 'POST', and 'DELETE')

5. Login ('/login', 'GET' and 'POST')
* This page displays login form

6. Sign-Up ('/signup', 'GET' and 'POST')
* This page displays sign-up form
