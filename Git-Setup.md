If you still have code to push in your fork that has to be merged, push it out and let me know. Once it's merged, you can follow the rest of this instruction set.

If you have no code to push then delete your GitHub fork under settings. Then you can delete your cloned version with

`$ rm -rf cloned-directory`

Then go ahead and clone the repo with this:

`$ git clone git@github.com:steampunkrpg/steampunk-rpg-main.git steampunk-rpg`

If that doesn't work then do this: 

`$ git clone https://github.com/steampunkrpg/steampunk-rpg-main.git steampunk-rpg`

OK. Now you have the repo cloned and can view it with `$ls`. Enter the directory with `$cd steampunk-rpg`. 

Now view your branches with `$git branch`.
You should see something like this:

`$git branch`

`* master`


The star indicates that you are on master. Before you make a new branch you should generally be on master with a clean repo which can be checked with `$git status`. Everyone should make a new branch for their own work with the following command:

`$git checkout -b *your-lower-case-name-here*`

This will create a new branch and then switch to it. To switch back to master or to another branch, make sure you have committed or stashed all your work and use this:

`$git checkout master`

You should NEVER push directly to master. Push to your own branch, then merge on the merge branch when you have work that's ready. Check the project and make sure that it is bug free. Then merge on to master. You can push to your branch with the following commands:

`$git checkout your-branch-name`

`$git add *`

`$git commit -a`

`$git push origin your-branch-name`

To merge your work:

`$git checkout -b merge merge` (first time, subsequent times just needs `$git checkout merge`

`$git merge your-branch-name`

Fix any merge conflicts. Make sure that everything works properly. 

`$git checkout master`

`$git merge merge` (in retrospect, calling the branch `merge` was probably not he best of ideas)

`$git push origin master`

