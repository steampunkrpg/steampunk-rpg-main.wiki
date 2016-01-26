To add a remote, cd into the directory where the main repo is located:
`$ cd ~/projects/steampunk-rpg-main`

Then type the following command
`$ git remote add **name** *url*` where **name** is the name you want to call the remote. Personally I find it easiest to call it the name of the owner. The *url* is the git url which can be found under the owner's GitHub page for the repo.

So for me, I type the following:
`$ git remote add nikit git@github.com:Nefari0uss/steampunk-rpg.git`

As a naming convention for the main repository, it may be easiest to call it 'main'.

To pull a branch you can do:

`$ git pull origin master` for ***YOUR*** repository.


`$ git pull nikit master` for *Nikit's* repository.


`$ git pull origin bugfix` for the branch `bugfix` in ***YOUR*** repository.


`$ git pull main master` to pull the main repository.

If there are any conflicts, you should fix them accordingly. It is usually best to start with a clean repository (run git status and ensure that there is nothing in the staging area) for this so that if there are any conflicts, you can simply accept the version held by GitHub (so long as you have not committed any work after the merge). One thing you can do to help mitigate any damage is to start with a clean repository and then make a new branch. Pull into the new branch and pull there.


***NOTE:*** I do not know how the GitHub application is affected by this. Please make sure that you are the only one with write access to your own repos so that no one else can accidentally write to it. Furthermore, always make sure that you are pushing to your own repository. 'git status' is your friend.


Here is everyone's repository links for quick access (in no alphabetical order by username):
* Mike: 'https://github.com/alquist2/steampunk-rpg-main'
* Chris: 'https://github.com/CMakepeace/steampunk-rpg-main'
* Caleb: 'https://github.com/crunderwood/steampunk-rpg-main'
* Nikit: 'https://github.com/Nefari0uss/steampunk-rpg'
* Jared: 'https://github.com/nulray/steampunk-rpg-main'
* Hiroki: 'https://github.com/thehbomb34/steampunk-rpg-main'