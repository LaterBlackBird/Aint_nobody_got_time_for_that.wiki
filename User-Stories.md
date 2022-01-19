# User Stories

## Users
### Sign Up
* As an unregistered and unauthorized user and I click the sign-up link, I am directed to the sign-up page with a form before accessing any part of the site.
    * When I'm on the `/signup` page:
        * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the sign-up form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.

### Login
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the `/login` page:
        * I would like to be able to enter my email and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the lob-up form.
            * So that I can seamlessly access the site's functionality
        * Once logged in, I want to be directed to the main page showing all of my created meal plans
    * When I enter invalid data on the log-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` page to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either /login pages:
        * I can click on a Demo User button to log me in and allow me access as a normal user.
            * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to the login page.
            * So that I can easily log out to keep my information secure.

***

## Meal Plans
### Read current meal plans
* After logging in, I am redirected to my homepage which displays all currently created meal plans
    * So that I have access to options for adding, editing, or deleting meal plans

### Create a meal plan
* As a logged in user, I want to be able to create a new meal plan.
    * While on my homepage:
        * I can add a meal plan by pressing a button on the meal plan portion of the page

### Edit a meal plan
* As a logged in user, I want to be able to edit one of my created meal plans.
    * While on the homepage:
        * I can access the edit meal plan option in the menu
             * So I can change the meal plan to better suit my vision for it

### Delete a meal plan
* As a logged in user, I want to be able to delete one of my created meal plans.
    * While on the homepage:
        * I can access the delete meal plan button
            * So I can remove the meal plan when it no longer is needed

***

## Daily Schedules
### View daily schedules
* As a logged in user, I want to view all daily schedules associated with a meal plan and their respective recipes.
    * While on the homepage and a meal plan has been selected:
        * I can view a list of daily schedules with their recipes

### Create a daily schedule
* As a logged in user, I want to be able to create a new daily schedule.
    * While on the homepage and a meal plan has been selected:
        * I can add a daily schedule by pressing a button in the daily schedule display

### Edit a daily schedule
* As a logged in user, I want to be able to edit a daily schedule.
    * While on the homepage and a meal plan has been selected:
        * I can edit a daily schedule by pressing a button in the daily schedule navigation bar
            * So I can edit a daily schedule to better suit my needs

### Delete a daily schedule
* As a logged in user, I want to be able to delete a daily schedule.
    * While on the homepage and a meal plan has been selected:
        * I can delete a daily schedule by pressing a button on the daily schedule navigation bar
            * So I can delete a daily schedule that is no longer needed.

### Add a recipe
* As a logged in user, I want to be able to add recipes to a daily schedule.
    * While on the homepage and a meal plan has been selected:
        * I can search for a recipe and add it to my daily schedule
            * So I can plan my foods for each day