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
* `POST /api/bookings`
* `PUT /api/bookings/:bookingId`
* `DELETE /api/bookings/:bookingId`

## Reviews
_Users can create, view, edit, and delete artist reviews_

* `GET /api/artists/:artistId/reviews/`
* `POST /api/artists/:artistId/reviews/:reviewId/`
* `PUT /api/reviews/:reviewId/`
* `DELETE /api/reviews/:reviewId/`

## Artists
_Users can view artists. Bonus: Users can sign up as an artist to create and edit artist profile_
* `GET /api/artists`
* `GET /api/artists/:artistId`
* `POST /api/artists` (Bonus Feature)
* `PUT /api/artists/:artistId` (Bonus Feature)

## Search (In Progress)
_Users can search artists by name_
* `GET /api/search/:searchQuery`

## Favorites (In Progress)
_Users can save and un-save their favorite artists_
* `POST /api/favorites` 

## Direct Messages between Users and Artists (In Progress)
_Users can send messages to other users or groups of users_

### Threads (In Progress)
* `GET /api/threads`
* `GET /api/threads/:threadId`
* `POST /api/threads` 

### Messages (In Progress)
* `GET /api/threads/:threadId/messages`
* `POST /api/threads/:threadId/messages`


