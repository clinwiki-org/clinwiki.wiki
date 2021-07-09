Clinwiki Heroku Deployment for NodeJS


Production is deployed from github’s main branch to an instance running on heroku.

Prerequisites
Have a heroku account and be invited to the clinwiki-notify project by the project owner.
Install the heroku CLI on your local machine. A guide to show you how to get the proper version for you machine is here: https://devcenter.heroku.com/articles/getting-started-with-nodejs#set-up

Then run the following:

`heroku login`

A browser window will open. Login with your heroku account. You only need to do this once.

Process
After doing a pull request of the final version into the main branch, run the following (if you are deploying a branch other than main than you need to do `git push heroku branch-name:main` : 

`heroku git:remote -a clinwiki-node`
`git checkout main`
`git pull origin main`
`git push heroku main`
`heroku ps:scale worker=1`

If you need to run the app with out the data-pipeline do not run the heroku ps:scale worker=1 line.

If you get an error that the remote is ahead of your current branch you need to either force push or pull main into your current branch with `git pull heroku main` which will pull the current branch into your branch


This pushes the code which Heroku builds and then runs the command in the Procfile in the root of the git repo. There should be two processes being run: A worker and a web. The worker process is the data pipeline and web is the node/express server.

Confirmation

Run the following:


`heroku logs --tail`


You should see the ascii clinwiki log in the logs and no errors in the worker thread.




