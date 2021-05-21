# Frontend Routes

# User-facing routes

## ```/```
### Home page
This page displays the five key Images that rotate, a navigation bar with login/signup or logout buttons, and a footer with the creator's information.
* ```GET /```

## ```/login```
### Log in page
This page displays a log-in form
* ```GET /login```
* ```POST/login```

## ```/signup```
### Sign up page
This page displays a signup form
* ```GET /signup```
* ```POST /signup```

## ```/photos```
This page displays all the photos a logged-in user has posted, as well as a navigation bar with login/signup or logout buttons. There will also be buttons on the page that allow the user to post photos and a footer with the creator's information.
* ```GET /photos```

## ```/:photoId```
This page displays individual photos, as well as a navigation bar with login/signup or logout buttons, and a footer with the creator's information. If the logged-in user owns the photo, this page also displays an edit and delete button.
* ```GET /:photoId```
* ```POST /:photoId``` (to delete photo)

## ```/photo-new```
This page displays a form with which a logged-in user can post a new photo, as well as a navigation bar with login/signup or logout buttons and a footer with the creator's information.
* ```GET /photo-new```
* ```POST /photo-new```

## ```/:photoId/edit```
This page will display an existing photo a user has written as a form that they can make edits and submit.
*  ```GET /:photoId/edit```
*  ```POST /:photoId/edit```

## ```/user/:id```
This page displays an individual’s user profile page. This page will have a gallery of photos and albums that the user has created.
* ```GET /user/:id```