## [Travis-CI](#tools-travis-ci)

TravisCI is a hosted, distributed continuous integration service used to build and test projects hosted at GitHub. Team Iris will use TravisCI’s capabilities to automatically build and run tests (which we design) on all code that our programmers commit and attempt to push to a branch. 

We will use a Webhook to integrate TravisCI with Github that will automatically begin to run tests on the pull request. You can see the results on the pull request itself or the TravisCI project page for a more detailed log.

Here is what it looks like on an example pull request in practice:

<img src="https://lh6.googleusercontent.com/Hmj2uVnR5D86RFxSTycFGNFN2rXsEatti31CcfMDcgJf1phFwwxIdt7dzovpZzO4NJJ5xUuqVJHX0yA=w1139-h947" alt="Example pull request using Travis CI">

**Fig. 2** - Example pull request using Travis CI retrieved from https://code.tutsplus.com/articles/team-collaboration-with-github--net-29876.

The rules are simple:

* **If it doesn’t pass the test, don’t merge.**
* **If no tests written are written for some code? No merging allowed!**

For more information on continuous integration using Travis CI see Tool 6: Continuous Integration at the page linked in Fig. 2 above.
