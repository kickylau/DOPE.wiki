# User-facing routes


## Nav Bar
* `GET /`
* `GET /login`
* `GET /signup`
* `POST /logout`
* `GET /cafes`


## `/`

### Home page

This page displays the main home page



## `/login`


### Login page

This page displays a login form



* `GET /login`
* `POST /login`


## `/signup`

This page displays a signup form.


### Sign up page



* `GET /signup`
* `POST /signup`


## `/cafes`

This page displays NYC doggy cafes. Every login user or demo user can add a new doggy cafe business page. Every login user or demo user can leave a comment on every cafe business. Each cafe has an edit and delete button if it belongs to the currently logged in business user.



* `GET /cafes/:cafeId`
* `GET /cafes/new`
* `GET /cafes/:cafeId/comments`



## `/cafes/new`

This page displays a form with which a logged in or a demo user can craft a new doggy cafe business.



* `POST /cafes/new`


## `/cafes/:cafeId`

This page displays individual doggy cafe with associated comments. If the logged in or demo user owns the cafe, this page also displays an edit and delete button. Every logged in or demo users can leave comments under the business. The logged in users who posted those comments can update or delete them.



* `GET /edit`
* `POST /delete`
* `POST /comments/new`
* `POST /comments/:commentsId/delete`
* `GET /comments/:commentsId/edit`


## `/cafes/:cafeId/comments/:commentsId/edit`

This page has a form where you can edit the comment.


* `POST /cafes/:cafeId/comments/:commentsId/edit`



