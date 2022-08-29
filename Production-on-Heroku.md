## URL: http://lessoner.herokuapp.com/

When you want to push project on heroku:

* ###  Install Heroku CLI on your local computer.
_How to install Heroku CLI: https://devcenter.heroku.com/articles/heroku-cli#install-the-heroku-cli_

_Check your version:_ $ heroku --version

* ### Login in heroku account's:
_In browser:_ $ heroku login

_In command line:_ $ heroku login --interactive

* ### Check remote connection:

$ git remote -v

_You should see:_

![git_remote](https://user-images.githubusercontent.com/110627917/185913749-1ff10b78-6440-485d-8308-bfa36d13d8a4.png)

_If you didn't see heroku remote:_

$ heroku git:remote -a lessoner

* ### Deploy to Heroku

_Before pushing you should sync changes from remote heroku branch:_ $ git pull heroku main


_After that you can push changes to heroku:_

_If all branches are merge:_ $ git push heroku main

_Or, if we don't care about missing commits, we can use:_ `git push -f heroku main`

_You also can migrate your database , if you have database changes in app:_ `heroku run rake db:migrate`
