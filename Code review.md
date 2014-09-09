# The Code Review Process

We use Pull Request in GitHub's Shared Repository Model. 
The nice description of the method used: http://wujingyue.blogspot.com/2012/12/pull-request-and-code-review-in-githubs.html.

In short the process of code review is as following:

1. Create a feature branch: **_git checkout -b feature_branch_name_**
1. Make your changes
1. Commit your changes
1. Push them: _**git push origin feature_branch_name**_
1. Issue a pull request on github (master as the base branch, feature as the head branch)
1. Wait for changes to be accepted. If you are asked to revise your changes, edit your branch and push the changes.
1. Clean up your history: **_git rebase master_**
1. Merge the feature branch into master: _**git checkout master**_ and then _**git merge feature_branch_name**_ (or git merge --squash feature_branch_name)
1. Push the changes to the master branch: _**git push origin master**_
1. Delete the feature branch: _**git branch -D feature_branch_name**_ and then _**git push origin :feature_branch_name**_

# The Code Review Common Checklist
