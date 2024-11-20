# User-Facing Routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/`

This page displays all artists, as well as a navigation bar with login/signup or logout buttons.

### Home page

* `GET /artists`

## `/artists/:artistId`

This page displays a webpage for an artist with tour information, as well as a navigation bar with login/signup or logout buttons.

### Artists page

* `GET /artists/:artistId`
* `GET /artists/:artistId/tours`

## `/artists/:artistId/merch`

This page displays a list of an artists merchandise, as well as a navigation bar with login/signup or logout buttons.

### Merch page

* `GET /artists/:artistId/merch`

## `/artists/:artistsId/manage-site`

This page displays a logged in artists tour and merch information with options to create, edit, and delete, as well as a navigation bar with logout buttons.

### Manage Site page

* `GET /artists/:artistId/merch`
* `POST /artists/:artistId/merch`
* `PATCH /artists/:artistId/merch`
* `DELETE /artists/:artistId/merch`

* `GET /artists/:artistId/tours`
* `POST /artists/:artistId/tours`
* `PATCH /artists/:artistId/tours`
* `DELETE /artists/:artistId/tours`