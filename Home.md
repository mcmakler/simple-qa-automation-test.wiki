Dear candidate, welcome to the wiki!

The demo application is already deployed and ready to QA.
It is reachable on [Heroku](https://admin-advertisement.herokuapp.com/advertisements).

To build the application on you own machine, follow these steps:

1. [Setup](https://github.com/mcmakler/simple-qa-automation-test/wiki/Setup)
1. [Build and run the application](https://github.com/mcmakler/simple-qa-automation-test/wiki/Build-&-Run)

***
TIP: to clean the environment, run `https://admin-advertisement.herokuapp.com/api/advertisements/db/drop?confirm=y`
***

# QA tasks

1. Write tests for the given user stories.
1. (bonus) Write Gherkin scenarios.
1. (bonus) Use protractor to execute your tests.
1. (bonus) Use [BrowserStack](https://www.browserstack.com/) to execute your tests.

## User stories

1. As a user, when I'm on the list view, I want to able to create new advertisements.

1. As a user, when I'm on the list view, I would like to click on an entry in the list to edit it.

1. As a user, when I'm on the advertisement form view, I must provide a price with a proper format.

1. As a user, when I'm on the advertisement form view, I must have a name.

1. As a user, when I'm on the advertisement form view, the save button is not active as long the form is not valid. 

1. As a user, after I create a new advertisement, I should see the created entry in the list.

1. As a user, after I update an advertisement, I should see the updated entry in the list.

1. As a user, when I'm on the list view and some one creates or updates an entry, I should receive proper information over WebSockets and see the live changes on my list.

1. As a user, when I'm on the list view, I can sort the list entries by name, in ascending and descending order.

1. As a user, when I create or edit an advertisement, I can press enter to submit the form.

1. As a user, when I create or edit an advertisement, I can press close the form by pressing escape.
