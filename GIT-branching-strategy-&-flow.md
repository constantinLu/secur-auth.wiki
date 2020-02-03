## Branching

Is the way to work on different versions of a repository at one time.

1. By default each repository has one branch named **master** - this will be the _release branch_.

2. A new branch **dev** it will be created. The purpose of this branch is for integration and testing. Here the feature branches will be merged (after code review), during the sprint. 

3. For each task, a **feature_branch** will be created (from dev branch). The branch will have the name: **feature/task_no** (e.g. feature/SEC-10). It is recommended to constantly _commit_ changes on this branch (and _push_). 

## Flow

* Create **feature_branch** from **dev** .
* Implement and _commit&push_.
* When implementation is completed, create _pull request_(and add reviewers).
* _Code review_ time: comment/approve -> submit review.
* When task is accepted (by each member of the team), _merge pull request._
* Test task on **dev** branch.
* We have to set a _code freeze_ time.
* After _code freeze_, the whole application will be tested on **dev** branch and, if the tests pass, **dev** will be merged on the **master** branch. 
* If bugs are found on dev branch, and there is not time to fix them before the demo, we can _revert_ the changes that introduced the bugs. 
* _Demo_ time.
* **DEV** branch will be updated with the master at the beginning of each sprint.


## How to create a Pull Request?

### IntelliJ: 
* VCS -> Git -> Create Pull Request -> choose project
* From Pull Request Window: Base Branch -> dev; Add Title (task name)  and Description -> OK
* Add reviewers from github.

### Github:
* From _Code_ tab -> Create pull request -> select branches -> Add Title (task name) + description -> Add Reviewers -> Create Pull Request
* The reviewers will be notified and they can do the code review. After pull request is accepted -> Merge pull request.






