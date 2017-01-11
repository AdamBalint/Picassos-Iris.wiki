# [Workflow](#tools-github)

The workflow we have chosen for Project Iris is GitHub flow. There is nothing special pertaining to Iris and how the GitHub flow works. All the normal rules of Github flow apply including:

* Create feature branches that follow the branch guidelines! (See below)
* The ‘master/release’ branch is always deployable
* Create pull requests when you want to merge your code. We do this to initiate conversation about the commits.

    * If you are making a pull request on a ‘development’ branch
        * Your pull request will try to merge with the ‘test’ branch
    * If you are making a pull request from the ‘test’ branch
        * Your pull request will try to merge with the ‘master/release’ branch
    * If you are making a pull request from the ‘master/release’ branch
        * Your pull request will try to merge with ‘development’ branch
    * If you are making a pull request from the ‘name_feature’ branch
        * Your pull request will try to merge with ‘development’ branch

<img src="https://lh3.googleusercontent.com/fCH08uY4bNwd-jyCufcc6Ld5oDeASEjuYPFKh_PjGzps7UzLUh2-mFSVpGDxULkpHrw1Bk_RzGpohcE=w1139-h947-rw" alt="Example of Simple Workflow Diagram" width="500" height="150" />

**Fig. 1** - Example of Simple Workflow Diagram

You can read more about GitHub flow at [https://guides.github.com/introduction/flow](https://guides.github.com/introduction/flow)


# [Rules](#rules)
## [Committing to Iris Repository](#committing)

Here are some simple guidelines team members are expected to follow throughout the development of Iris on Git.

### [Extend your Commit Messages](#commit-messages)

If you wrote a lot of code or implemented/changed a lot of functionality, chances are that the 50-character commit message limit simply isn’t enough to fully describe what you did.

In short, we ask you write the title of the commit to what you did (e.g ‘implemented cat pictures feature’) and the extended description that describes how you did it (e.g, ‘- added links to cats.txt’)

So we ask that you extend your commit messages. You can find out how to do that at the website linked in **Fig. 4**.

<img src="https://lh5.googleusercontent.com/gJ4QC9C7ms2ru3c3-_2ITBzcBxepTulRREqI5s5otgE-JjhfTvyDpYBTDoMP2skqbxtLcp-Z14ZyeXk=w1440-h826" alt="example extended commit example" />

**Fig. 4** - example extended commit retrieved from 
             https://git-scm.com/book/ch5-2.html.

Note that there is a blank line between the initial 50-character summary and the more detailed explanatory text. This blank line is required!

<h4>Bad Commit Examples</h4>

* Updated README.txt (Updated it how? Be specific with the work you’ve done.)
* Lol (This doesn’t tell anyone anything! Be professional and informative.)
* Moved file here, moved file there, did stuff here, edited title here, long commit message, gets longer...  (Long commit messages get cut off! Keep it short and to the point.)

<h4>Good Commit Examples</h4>

* Updated README.txt
    * Added syntax highlighting to code samples (Could be an extended commit.)
* Added syntax highlighting to code samples (If it’s simple enough, make it a title)
* Implemented feature
    * Modified keys in EXAMPLE.txt

### [Squash Your Commits](#squash)

We ask that team members squash their commits.

What do we mean by this?

Well, let’s say you implemented a feature, but you made 20 commits along the way. Although it’s great to commit often, these 20 commits for a single feature will unfortunately cloud the overall commit history of the project if left as is.

Fortunately, git has a feature called rebase that will allow you to squash those 20 related commits into a single descriptive commit of all the changes you’ve made!

Rebase is a great tool for local git clean-up, but please be warned: 

This is a potentially dangerous operation because you can rewrite a project’s history if misused. The golden rule is to NOT squash/rebase commits already in the remote repository. If you are ever unsure, contact the team!

For more information on how to do this, see http://blog.benjamin-encz.de/post/squashing-commits-with-git-rebase-guide/.

### [Don’t Force Push](#force-push)

Do not ever force push to master or someone else's feature branch. If you think you must, please contact the team, bring it up at a meeting or discuss it in the slack. Only with a majority consensus from the other team members should a team member ever perform a force push to the remote repository.

You may force push without consulting the team in the following scenarios:

1. You made a mistake in a recent git commit message and pushed it. So you amended the commit message and forced pushed it because you knew no one else was currently working on it.
2. You forgot to squash some commits. Luckily, no one else has been working on it since in said branch. So you pull the changes and squash them, then force push them.

### [Branch Management](#branch-mgmt)

So, you want to write a feature in your own branch? 

We ask that you follow this naming convention for your branches:

[initials] - feature-name (all lowercase, words separated by dashes)

E.g. say Adam Balint is working on adding a new generic button feature.

ab - add-button

The reason for this convention is that it quickly allows other developers to see who is responsible for a branch or feature at a glance. 

If you ever want to merge something in someone else's feature branch, make a pull request and discuss with them.
