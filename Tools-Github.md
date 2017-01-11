# ## Workflow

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

![Example of Simple Workflow Diagram](https://drive.google.com/open?id=0Byqz0buPczhhQkZQcHN1QUFmc1U)

Fig. 1 - Example of Simple Workflow Diagram

You can read more about GitHub flow at [https://guides.github.com/introduction/flow](https://guides.github.com/introduction/flow)
