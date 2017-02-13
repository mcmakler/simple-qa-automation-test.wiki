Dear candidate, welcome to the wiki!

The demo application is already deployed and ready to QA.
You can reach it on [heroku](https://admin-advertisement.herokuapp.com/advertisements)

To build the application on you own machine follow these steps:

1. [Setup](https://github.com/mcmakler/simple-qa-automation-test/wiki/Setup)
1. [Build and run the application](https://github.com/mcmakler/simple-qa-automation-test/wiki/Build-&-Run)

***
TIP: to clean the environment, run `https://admin-advertisement.herokuapp.com/api/advertisements/db/drop?confirm=y`
***

# QA tasks

1. Write tests for the given user stories
1. (bonus) Write Gherkin scenarios
1. (bonus) Use protractor to execute your tests
1. (bonus) Use [BrowserStack](https://www.browserstack.com/) to execute your tests

## User stories

1. As a user, when im on the list view, I am able to create new advertisements.

1. As a user, when im on the list view, i can click on an entry in the list to edit it.

1. As a user, when im on the advertisement form view, i must provide price in proper format, name cannot be empty.

1. As a user, when im on the advertisement form view, save button is not active, as long the form is not valid, so that i have to provide proper advertisement name and price.

1. As a user, after i create a new advertisement, i see the created entry in the list.

1. As a user, after i update an advertisement, i see the updated entry in the list.

1. As a user, after i create or update an advertisement, i receive websockets response.

1. As a user, when im on the list view and some one creates or updates advertisement, i receive proper websockets informations and see the live changes on my list

1. As a user, when im on the list view, i can sort the list entries by name, ascending and descending.

1. As a user, when i create or edit advertisement, i can press enter to submit the form.

1. As a user, when i create or edit advertisement, i can press close the form by pressing escape.
