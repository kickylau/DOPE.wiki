# User-facing routes


## Nav Bar
* `GET /`
* `GET /login`
* `GET /signup`
* `POST /logout`
* `GET /cafes`
* `GET /cafes/new`



## `/`

### Home page

This page displays the main home page



## `/login`


### Login page

This page displays a login form



* `GET /login`
* `POST /login`


## `/signup`

### Sign up page

This page displays a signup form.



* `GET /signup`
* `POST /signup`


## `/cafes`

### Cafes gallery display page

This page displays NYC local doggy cafes. Every logged in user or demo user can create a new doggy cafe business page. Every logged in or demo user can leave a comment on every cafe business. Each cafe has an update and delete feature if it belongs to the business owner. Each review also has a delete feature if it belongs to the logged in or demo user.

* `GET /cafes/:cafeId`



## `/cafes/new`

### Create cafe page

This page displays a form with which a logged in or demo user can craft a new doggy cafe business.


* `POST /cafes/new`



## `/cafes/:cafeId`

### Cafe detail page

This page displays individual doggy cafe business with associated reviews. If the logged in or demo user owns the cafe, this page also displays an update and delete button. Every logged in or demo users can leave comments under the business. The logged in users who posted those comments can delete them.


* `GET /cafes/:cafeId/edit`
* `POST /cafes/:cafeId/`
* `POST /reviews/new`
* `POST /reviews/cafes/:cafeId/`


## `cafes/:cafeId/edit`

### Cafe edit page

This page has a form where you can edit the cafe.


* `POST /cafes/:cafeId`



