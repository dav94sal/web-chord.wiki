# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as an artist.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying artists.
      * So that I can easily log out to keep my information secure.

## Artists

### View all Artists

* As a user, I want to be able to view a selection of artists.
  * When I'm on the `/` page:
    * I can view and select from a list of artists.
      * So that I can browse for my favorite or new artists.

### View single Artist

* As a user, I want to be able to view an artists info.
  * When I'm on the `/artists/:artistId` page:
    * I can view artist info.
      * So that I can find their music, upcoming shows, and merchandise.

## Tours

### View Tours

* As a user, I want to be able to view an artists tour dates.
  * When I'm on the `/artists/:artistId` page:
    * I can view a list of upcoming tour dates for a specific artist.
      * So that I can find a show near me.

## Merchandise

### View Merchandise

* As a user, I want to be able to view an artists merchandise and be directed to a shop.
  * When I'm on the `/artists/:artistId/merch` page:
    * I can view and select from a list of merchandise to purchase on an external site.
      * So that I can support my favorite artists.

## Manage Site

### Create Tour Dates

* As a logged in artist, I want to be able to create new tour dates.
  * When I'm on the `/manage-site` page:
    * I can easily add new tour dates.
      * So that I can update my fans when new shows are booked.

### Update Tour Dates

* As a logged in artist, I want to be able to edit my Tour Dates by clicking an Edit button associated with the Tour Date.
  * When I'm on the `/manage-site` page:
    * I can click "Edit" to make permanent changes to Tour Dates I have posted.
      * So that I can fix any errors I make in my Tour Dates.

### Deleting Tour Dates

* As a logged in artist, I want to be able to delete my Tour Dates by clicking a Delete button associated with the Tour Date.
  * When I'm on the `/manage-site` page:
    * I can click "Delete" to permanently delete a Tour Date I have posted.
      * So if the show gets canceled, I can easily remove it.

### Create Merchandise

* As a logged in artist, I want to be able to add new merchandise to my page.
  * When I'm on the `/manage-site` page:
    * I can easily add new merchandise.
      * So that I can provide new support opportunities.

### Update Merchandise

* As a logged in artist, I want to be able to edit my Merch by clicking an Edit button associated with the Merch.
  * When I'm on the `/manage-site` page:
    * I can click "Edit" to make permanent changes to Merch I have posted.
      * So that I can adjust prices when needed.

### Deleting Merchandise 

* As a logged in artist, I want to be able to delete my Merch by clicking a Delete button associated with the Merch.
  * When I'm on the `/manage-site` page:
    * I can click "Delete" to permanently delete Merch I have posted.
      * So if the Merch is out of commission, I can easily remove it.