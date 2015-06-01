##GitFlow

For our workflow in git, we will be using GitFlow. I am going to try and break it down into the basics but to really understand git in general and GitFlow specifically, go [here](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). Or if you want to see the actual article that created GitFlow, check it out [here](http://nvie.com/posts/a-successful-git-branching-model/). It is really clear and easy to read.

Also, if you're nervous about using git command line and don't want to learn (which you should), you can get Atlassian's SourceTree for a great Git UI. In fact, you may want to get it anyway for some of it's other useful functionality while you learn the git command line.

Anyway, here is GitFlow in a nutshell:

1. The master branch is only for releases and is never touched otherwise (except one special case I will address shortly)
1. All development is done by branching off the develop branch
1. Each feature gets its own special branch (off the develop branch)
1. When a feature is completed, a pull request is created to merge back with the develop branch
1. When a pull request is created, everyone reviews the code before it is accepted
1. When a release is ready, the develop branch is merged back with the master branch
1. The next cycle begins with a new develop branch
1. Any "hot fixes" (small bug fixes) branch and merge off of the master branch

Please get familiar with git in general. It will make this whole process 100% smoother.