At Daft Labs we use a Github Workflow for all projects where we administer the project repository. This procedure assumes you have a local running copy of the application, if not the following commands will most likely be enough to get going (do not copy `$ `):

1. `$ ``git clone git@github.com:daftlabs/<project_name>.git`
2. `$ ``git submodule update --init --recursive`
3. `$ ``vagrant up` *

We use vagrant and chef for provisioning development servers, so make sure you have the following dependencies installed on your machine.

(*) We now use docker instead of vagrant for several projects: see the docker setup page in this wiki.

* virtualbox
* vagrant
* vagrant omnibus
* _see [Provisioning a Computer for the First Time](https://github.com/daftlabs/creed/wiki/Provisioning-a-computer-for-the-very-first-time-(also-for-setting-up-a-new-user-on-a-machine))_

1. Once you are ready to begin development on a story the first step is to grab the reference to the story from Pivotal Tracker. This will be the story ID. Make sure you are on the master branch of the project and then pull the latest remote changes. Branch off of master using the Pivotal Tracker ID as the branch name.

2. Do awesome programming things to implement the requirements of the story.

3. Check your changes, both on files served by the virtual server on your dev machine and it terminal using git diff file_name.

ProTip: Any non trivial change is probably going to require some tests. You did write tests right?_

3. Push your branch to Github. When you are working from a newly created branch, you'll have to:

 `$ ``git push --set-upstream origin <your_new_branch_name>`

ProTip: Make sure your commit messages are useful. Any developer will be able to see what you did by generating a diff, but sometimes it’s hard to tell why your change was necessary, so make sure to address that. There is optional Pivotal Tracker integration support available. If you reference the pivotal tracker id in your commit message, it will automagically show up in the pivotal tracker activity history._ [http://pivotallabs.com/level-up-your-development-workflow-with-github-pivotal-tracker/](http://pivotallabs.com/level-up-your-development-workflow-with-github-pivotal-tracker/)

4. Open a pull request referencing your branch with the Github user interface. The description of the pull request should include a link to the Pivotal Tracker story.
As soon as your pull request is open, the RoboJim application will immediately run chef with your branch on the corresponding project continuous integration server. When the server is ready, RoboJim will execute the project’s test suite. If all tests pass he will comment on your pull request with a :+1:, or a :-1: down if otherwise. Every time you update a branch with a new commit, RoboJim will rerun the test suite, and then update with new comment.

5. At least 2 other developers or 1 lead project developer needs to review and sign off on your pull request. They will signify a sign off by commenting with a :cake: .

6. Once you have approval from RoboJim and you have passed code review, you may now merge your branch into master.

## Deployment Schedule?
Client dependent, so ask your nearest project manager.

## Tips

```
git branch --merged master | grep -v "\* master" | xargs -n 1 git branch -d`
```
Deletes all branches from Github that have already been merged into master.