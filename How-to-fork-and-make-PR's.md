Okay this is my third attempt to fork libgdx and try to contribute code so I'll list here the steps that are needed:
* Go to https://github.com/Libgdx/libgdx
* Click on "fork".
* Create a new branch, `git checkout -b branchname`
* Push the branch to your repository, `git push origin update-modifiers`
* Make the changes and commit and push them as usual (`git add -A`, `git commit -m "Message"`, `git push`).
* Go to your branch on github and click "create pull request."

If libgdx updates, the fork also needs to be updated, follow these steps:
https://help.github.com/articles/merging-an-upstream-repository-into-your-fork/

After that has been done, merge the master branch into your custom branch.

When you want to change something:
* Make a branch for it using `git checkout -b nameofthechange`.
* Commit your modifications.
* Push them to github with `git push origin nameofthechange`.
* Go to github and click on "Compare & Pull request" on the new branch. Merge them to the libgdx master branch. Don't merge them into your forked repo, as the change will come in anyway when we sync the fork (if the libgdx contributors accept it).