## Working agreement
When you start working on the ticket you need:
* ### Switch to `development` branch `git checkout development`
* ### Run `git fetch -p` to sync remote branches with your local ###
* ### Run `git pull` to sync changes from remote development branch ###
* ### Create a new branch from the development `git checkout -b <branch-name>`
* ### Branch name should be taken from the ticket: 

<img width="1239" alt="image" src="https://user-images.githubusercontent.com/7360925/185737484-c5d5f083-d132-43b5-a2df-96bd99ad04f9.png">

* ### When you add files for a commit, all you will need to do is specify this ticket number with a grid sign in the comment name `git commit -m "[#55]_ Commit name"`:

![2022-09-06_16-33-05](https://user-images.githubusercontent.com/110627917/188645289-581d4b5d-292b-4b35-8ace-10faf3c0d268.png)

_If you wrote the ticket number correctly, the card will automatically move to the review column when you create the pool request. When the pool request is approved by 4 people and the branch is merged with the development branch, the ticket will automatically move to the testing column._

* ### When ticket is ready you need to push your changes to the Github `git push origin <branch-name>` and move your ticket to `review` column in Trello. Note, that you should be in your branch to do this.

* ### Then you need to create a Pull Request. You can use link from the console:
 
<img width="1324" alt="image" src="https://user-images.githubusercontent.com/7360925/185737714-230b7555-0fa0-4b6d-8940-bf6cac33b2a9.png">

### Or from the Github directly: 

<img width="1586" alt="image" src="https://user-images.githubusercontent.com/7360925/185737752-737031a5-97c7-4132-b9fd-d922f4831bba.png">

* ### In Pull Request `base` branch should be `development` and source branch should be your working branch: 

<img width="1557" alt="image" src="https://user-images.githubusercontent.com/7360925/185737888-2ad1e2ab-2b19-47bd-8c44-afc8b441905c.png">

* ### Also you need to assign Pull Request to yourself and assign all team as reviewers:

<img width="1507" alt="image" src="https://user-images.githubusercontent.com/7360925/185737961-5e231128-bd46-48de-a5fe-afb371081a0a.png">

* ### And click `Create pull request` button.
* ### Post a message with link to your PR in `pr-review` slack channel and left a comment with link to the PR in the Ticket: 


<img width="1541" alt="image" src="https://user-images.githubusercontent.com/7360925/185738171-56278e91-a2aa-46a3-bdc6-15de54539a98.png">

<img width="760" alt="image" src="https://user-images.githubusercontent.com/7360925/185738389-2ee2e4d9-de8d-4045-93e2-bc331ecb6cf6.png">

* ### After the ticket will receive at least 2 approvals, ticket should go to the `testing` column in Trello.
* ### When testing is completed, ticket should go to the `Completed` column.