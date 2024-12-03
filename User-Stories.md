# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, first name, last name, and preferred password on a clearly laid out form.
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
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying all chores for the household.
      * So that I can easily log out to keep my information secure.

## Chores

### Create Chore

* As a logged in user, I want to be able to post a new Chore.
  * When I'm on the `/chores` page:
    * I can write and submit a new Chore.
      * I can assign the chore to any existing user if I want to.
      * I can assign a due date to the chore if I want to.

### Viewing Chores

* As a logged in _or_ logged out user, I want to be able to view chores for the household.
  * When I'm on the `/chores` page:
    * I can view the chores for the household.
      * So that I can see what has been completed and what still needs to be completed.


### Updating Chores

* As a logged in user, I want to be able to edit my Chores by clicking an Edit button associated with the Chore anywhere that Chore appears.
  * When I'm on the `/chores` or `/users/:id/chores` pages:
    * I can click "Edit" to make changes to the Chores I have posted.
      * So that I can fix any errors I make in my Chores.
      * So that I can assign or un-assign the chore to a user.
      * So that I can add, change, or remove a due date on a chore.
    * I can mark my Chores as completed.
      * So that I can check and uncheck each chore assigned to myself.

### Deleting Chores

* As a logged in user, I want to be able to delete my Chores by clicking a Delete button associated with the Chore anywhere that Chore appears.
  * When I'm on the `/chores` or `/users/:id/chores` pages:
    * I can click "Delete" to permanently delete a Chore I have posted.
      * So that when something no longer needs to be done or if there's a duplicate chore, I can easily remove it.

## Expenses

### Create Expense

* As a logged in user, I want to be able to post a new Expense.
  * When I'm on the `/expenses` page:
    * I can write and submit a new Expense.
      * I can assign the expense to any existing user.
      * I can assign a due date to the expense.

### Viewing Expenses

* As a logged in _or_ logged out user, I want to be able to view expenses for the household.
  * When I'm on the `/expenses` page:
    * I can view the expenses for the household.
      * So that I can see what has been paid and what still needs to be collected.


### Updating Expenses

* As a logged in user, I want to be able to edit my Expenses by clicking an Edit button associated with the Expense anywhere that Expense appears.
  * When I'm on the `/expenses` or `/users/:id/expenses` pages:
    * I can click "Edit" to make changes to the Expenses I have posted.
      * So that I can fix any errors I make in my Expense name or amount.
      * So that I can change a due date on an expense.
    * I can mark my due Expenses as paid.
      * So that I can check and uncheck each expense assigned to myself.

### Deleting Expenses

* As a logged in user, I want to be able to delete my Expenses by clicking a Delete button associated with the Expense anywhere that Expense appears.
  * When I'm on the `/expenses` or `/users/:id/expenses` pages:
    * I can click "Delete" to permanently delete a Chore I have posted.
      * So that when an expense is posted in error, I can easily remove it.