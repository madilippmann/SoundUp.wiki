# Users / Auth
### Sign Up

_**As an unregistered user, I want to be able to sign up for the website.**_

* When I'm on the splash page and open the signup modal:
     * I would like to be able to enter my email, name, and preferred password on a clearly laid out form.
     * I would like the website to log me in upon successful completion of the sign-up form.

* When I enter invalid data on the signup form:
     * I would like the website to inform me of the validations I failed to pass.

### Log in

_**As a registered and unauthorized user, I want to be able to log into my account.**_

* When I'm on the splash page and open the login modal:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-in form.

* When I enter invalid data on the login form:
    * I would like the website to inform me of the validations I failed to pass.

### Demo User / Public

_**As a logged out user, I would like a demo user button that allows me to visit the use of the site's features as a guest.**_

* When I'm on the splash page's signup and login modals:
    * I can click on a Demo User button to log me in and allow me access as a normal user.

### Log Out

_**As a logged in user, I want to log out via a log out button on the navbar.**_

* While on any page of the site:
    * I can log out of my account and be redirected to the login splash page.

# Bookings Feature

### Creating Bookings
_**As a logged in user, I want to be able to book artists.**_

* When I'm on the the /artists/:artistId page:
    * I can fill out a form to book that artist.

### Viewing Bookings
_**As a logged in user, I want to be able to view all my upcoming and previous bookings**_

* When I'm on the /dashboard page:
    * I can view my upcoming bookings previews under the upcoming bookings tab.
    * I can view my previous bookings previews under the previous bookings tab.
    * I can view all of a booking's information (both upcoming and previous) in a modal upon selecting that booking preview.

### Editing Bookings

_**As a logged in user, I want to be able to change existing bookings**_

* When I'm on the /dashboard page and open an individual booking's modal:
    * I can edit button the prefilled form on the booking modal and submit the form to update my booking details.

### Deleting Bookings:

_**As a logged in user, I want to be able to cancel bookings.**_

* When I'm on the /dashboard page and open an individual booking's modal:
    * I can select a delete button that will cancel my booking and remove it from my bookings page.
 
# Reviews Feature
### Creating Reviews

_**As a logged in user, I want to be able to review artists.**_

* When I'm on the artist/:artistId page:
    * I can add a written review and rating for the artist.

### Viewing Reviews

_**As a logged in user, I want to be review an artist.**_

* When I'm on the /artist/:artistId page:
    * I can view all artist reviews written by both myself and other users.

* When I'm on the /dashboard page under the reviews tab:
    * I can view the artist card for each artist I have reviewed. Upon clicking that card, I will be redirected to the section of the artist's page where my comment exists.

### Editing Reviews

_**As a logged in user, I want to be able to edit my reviews.**_

* When I'm on the /artist/:artistId page:
    * I can click an edit button that will render a prefilled form with my review.
    * I can edit that form to change my rating and/or my comment.

### Deleting Reviews

_**As a logged in user, I want to be able to delete a review.**_

* When I'm on the /artist/:artistId page:
       * I can select a delete button that will delete my review and remove it from the comment section of that artist's page.

# Search Feature (In Progress)

_**As a logged in user, I want to be able to search artists by name and genre.**_

* When I type a query into the search bar from any page of the site:
    * I will be shown a list of results that match or are related to my query.
    * I can click on one of the listed results and be redirected to that artist's page.


# Favorites Feature (In Progress)

### Creating / Deleting Favorites
_**As a logged in user, I want to be favorite or un-favorite favorite any artist.**_

* When I'm on the /artists/:artistId page:
    * I can click a button to add that artist to my list of favorite artists.
    * I can click that favorite button again to remove that artist from my list of favorite artists.

### Viewing Favorites
_**As a logged in user, I want to be view my favorite artists.**_

* When I'm on the /dashboard page:
    * I can selected a tab that will display preview cards for all my favorited artists.
    * Upon selecting one of those artist preview cards, I will be redirected that that artist's page.

# Artist Account Feature (In Progress)
### Creating Artists 

_**As a logged out user I want to be able to signup for a regular account with added artist permissions.**_

* When I'm on the /signup page:
    * I can select a 'signup as artist' checkbox to add artist feature and permissions to my account
    * Upon selecting the 'signup as artist' checkbox, an additional form will appear in which I can add my relevant artist information before submitting my full signup form.

_**As a logged in normal user I want to be able to change my account settings so that I can be listed as an artist.**_

* From anywhere on the site, when I select the 'upgrade to artist' option from the user dropdown in the nav bar:
    * A modal will pop up with a form for me to submit the addition information needed to create my artist page.

### Viewing Artists 

_**As a logged in user with an artist account, I want to be able to view my artist profile and other artist profiles.**_

* When I'm on the /artists/:artistId page:
    * I can see my full artist page.


### Editing Artists

_**As a logged in user with an artist account, I want to be able to up my artist profile.**_

* When I'm on the /artists/:artistId page:
    * I can select an edit button, after which a modal with an editable prefilled form will appear.
    * Upon submitting that form with my adjusted information, my artist profile page will be updated.


# Direct Messaging (In Progress)

### Creating Message Threads
* When I'm on the /messages page:
    * I can search for and select an artist to start a new message thread with.

### Viewing Message Threads:
* When I'm on the /messages page:
    * I can see all the message threads between myself and other artists listed out in the sidebar.


### Creating Messages
* When I'm on the /messages page and have selected a specific message thread:
    * I can send a message to that artist.

### Viewing Messages
* When I'm on the /messages page and have selected a specific message thread:
    * I can view all messages between myself and the selected artist.


