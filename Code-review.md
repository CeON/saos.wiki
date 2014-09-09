We use Pull Request in GitHub's Shared Repository Model. 
The nice description of the method used: http://wujingyue.blogspot.com/2012/12/pull-request-and-code-review-in-githubs.html.

In short the process of code review is as following:

1. Create a feature branch: git checkout -b feature_branch_name
1. Make your changes
1. Commit your changes
1. Push them: git push origin feature_branch_name
1. Issue a pull request (master as the base branch, feature as the head branch)
1. Wait for changes to be accepted. If you are asked to revise your changes, edit your branch and push the changes.
1. Clean up your history: git rebase master
1. Merge the feature branch into master. git checkout master and then git merge feature (or git merge --squash feature)
1. Push the changes to the master branch: git push origin master
1. Delete the feature branch: git branch -D feature_branch_name and then git push origin :feature_branch_name
