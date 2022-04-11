## Users
_Unregistered users can signup for an account_
* `POST /signup`

_Registered users can login_
* `POST /login`

_Logged in users can logout_
* `POST /logout`

## Bookings
_Users can create, view, edit, and delete musician bookings_

* `GET /api/bookings`
* `GET /api/bookings/:bookingId`
* `POST /api/bookings`
* `PUT /api/bookings/:bookingId`
* `DELETE /api/bookings/:bookingId`

## Reviews
_Users can create, view, edit, and delete artist reviews_

* `GET /api/reviews/:reviewId/comments`
* `POST /api/reviews/:postId/comments`
* `PUT /api/reviews/:postId/comments/:commentId`
* `DELETE /api/reviews/:postId/comments/:commentId`

## Artists
_Users can view artists or sign up as an artist to create and edit artist profile_
* `GET /api/artists`
* `GET /api/artists/:artistId`
* `POST /api/artists`
* `PUT /api/artists/:artistId`

## Search (bonus)
_Users can search artists by name_
* `GET /api/search/:searchQuery`

## Favorites (bonus)
_Users can save and un-save their favorite artists_
* `POST /api/favorites` 

## Direct Messages between Users and Artists (bonus)
_Users can send messages to other users or groups of users_

### Threads (bonus)
* `GET /api/threads`
* `GET /api/threads/:threadId`
* `POST /api/threads` 

### Messages (bonus)
* `GET /api/threads/:threadId/messages`
* `POST /api/threads/:threadId/messages`


