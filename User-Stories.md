# Log-in/Log-out and Sign-Up
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/register` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
       * So that I can seamlessly access the site's functionality
 * When I enter invalid data on the sign-up form:
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
       * So that I can try again without needing to refill forms I entered valid data into.
## Log in
* As an unregistered/unauthorized user, I want to be able to log in to the website via a log-in form.
   * When I'm on the `/login` page:
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the log-in form.
        * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the log-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my 
        password).
         * So that I can try again without needing to refill forms I entered valid data into.
## Demo User
* As an unregistered/unauthorized user, I would like an easy-to-find and clear button on the `/users/login` page to allow me to 
  visit the site as a guest without manually signing up or logging in.
   * When I'm on the `/login` page:
      * I can click on a Demo User button to log me in and allow me access as a normal user.
        * So that I can test the site's features and functionality without needing to stop and enter credentials.
## Log Out
* As a logged in user, I want to log out via an easy-to-find log out button on the navigation bar.
   * While on any page of the site:
      * I can log out of my account and be redirected to log-in form.

# Games
## Create Games
* As a logged in user I wanna be able to create a game
  * When I am on the `/` page:
     * I can create a game by selecting two teams that are scheduled to have a game today
         * So I can create a room to chat with other users about the game

## Edit Games
* As a logged in user I wanna be able to edit a game
  * When I am on the `/` page:
    * I can update the teams in a game that I have posted
       * In case I made an error when selecting the teams

## View Games
* As a logged in user, I want to be able to view a selection of games to chat about
  * When I am on the `/` page:
    * I can view a list of games
      * So that I can view and interact all the games posted by users across the site
* As a logged in or logged out user I want to be able to view a specific game and its associated chirps and likes
  * When I am on the `/games/:gameId` page:
    * I can view the score of the game as well as all the chirps and liked chirps on that particular game
      * So I can interact with other users who are also interested in the game

## Delete Games
* As a logged in user, I want to be able to delete a specific game I created
  * When I am on the `/` or `/games/:gameId` page:
    * I can delete the game if I created it
      * In case the game has concluded or I'm not interested in the game anymore

# Chirps
## Create Chirps
* As a logged in user I wanna be able to create a chirp on a game
  * When I am on the `/games/:gameId` page:
     * I can create a chirp
         * So I can share my thoughts about the game

## Edit Chirps
* As a logged in user I wanna be able to edit a chirp
  * When I am on the `/games/:gameId` page:
    * I can click a button to update the content of the chirp
       * Just in case I made a mistake or have more to say

## View Chirps
* As a logged in or logged out user, I want to be able to view a selection of recent chirps
  * When I am on the `/games/:gameId` page:
    * I can view a list of chirps
      * So that I can view and interact with other people's recent opinions on a game

## Delete Chirps
* As a logged in user, I want to be able to delete a specific chirp I created
  * When I am on the `/games/:gameId` page:
    * I can delete the chirp if I created it
      * In case I don't want anyone to see the chirp anymore

# Likes
## Creating Likes
* As a logged in user, I want to be able to like a chirp
  * When I'm on the `/games/:gameId` page:
    * I can like a chirp
      * So I can let others know that I agree with the users chirp
## Viewing Likes
* As a logged in or logged out user, I want to be able to view the amount of likes on a chirp
  * When I'm on the `/games/:gameId` page:
    * I can view the amount of likes that are on a chirp
      * So I can determine if I agree with a popular chirp or not
## Deleting Likes
* As a logged in user, I want to be able to remove likes I have made on a chirp
  * When I'm on the `/games/:gameId` page:
    * I can remove a like from a chirp
      * So if I change my mind about a the chirp I can remove the like
