[[Home]] | [[GIT]] 

GIT Commands

## SETTING UP GIT: 

``` git config --global user.name  "ABCD"  ```

``` Git config --global user.email abcd@abcd.com ```

` Git config --global color.ui true `

`Git remote add origin https://github.com/try-git/try_git.git`  //create a link to git server and call that remote link as origin 

`Git remote rm origin` //will remove the remote line 

## How to know which all configuration has been set? 

`git config --list --show-origin `

## Cloning in GIT: 
Go to the respective local computer directory where you wish to clone the Git repository & do: 

`$ git clone dir_URL`  

**If there is a submodule(link to another Git repo inside of a Git repo) present in the Repo which needs to be cloned as well** 
Recursive:  
`git clone --recursive https://github.com/abcd/abcd_Android.git`

## If the password of GIT changes how to reset in command line:  

## From adding files to pushing them:

`Git status ` 

`Git add *`  //will add all files & recheck thru Status 

`git commit -m "desc." `  // will update in local copy till this step since you haven't pushed code OR commit log text on to the git server.

`Git log`  //after commit you can see the log of all files that you have commited 

`Git push origin master` //to push updates 

`Git push -u origin <branch_name like: master etc> `//Using -u : To save your preference of remote push location on git, so that from next time you can just write while working: `git push`


`Git pull origin master `// will pull the new updates 

__*journey diagram*__ 

Stage-> Commit -> Push 

(add)      (commit)   (push) 

## Branch name paradigms:

In git :  
The local branch name is 'master' by default 


 Names: origin(remote name)  | Master(local)   

## Creating a new branch:

`Git branch -a` //would display all branched in your repo, along with which branch you are at and which remote the HEAD is at.

`Git branch name` //name is the new branch that we want to create  

`Git branch`  // it displays all the branches  

`Git checkout branch_name` //will jump you to other branch 

`Git branch -d branch_name` //for deleting a branch 

Go to you master branch & write: `Git merge branch_name/Origin `



## DELETING A FILE:

`Git rm '*.txt'`  //will remove files from disk + stage the removal for us.  

`Git reset [file]`  //will remove from stage but will retain on disk. 



## DELETING A BRANCH: 

* LOCAL BRANCH 

   1. `git branch -d 'branch_name'` // deletes only if it has been merged in the upstream branch 

   1. `git branch -D 'branch name'`  //Forcibly deletes a branch 

* REMOTE BRANCH 

   1. `git push origin --delete {the_remote_branch}` //will delete "remote branch" & "origin/remote branch"(which is a 3rd local branch whose work is to keep track of the remote branch) Don’t put '{}' around the branch name 



## FETCHING FROM REMOTE: difference between Fetch & Pull:

git pull does a git fetch followed by a git merge. 

Git fetch origin //to copy everythign from origin(online branch) to local 

When you use pull, Git tries to automatically do your work for you. It is context sensitive, so Git will merge any pulled commits into the branch you are currently working in. pullautomatically merges the commits without letting you review them first. If you don’t closely manage your branches, you may run into frequent conflicts. 

When you fetch, Git gathers any commits from the target branch that do not exist in your current branch and stores them in your local repository. However, it does not merge them with your current branch. This is particularly useful if you need to keep your repository up to date, but are working on something that might break if you update your files. To integrate the commits into your master branch, you use merge. 

## REMOVING **UNSTAGED** ITEMS FROM LOCAL:

1. `Git reset --hard` 

1. `Git checkout -- .  `

__*Removing untracked files & derectories*__ : 

1. `Git clean -f -d`  // f: force , d:directories 


## REMOVING **STAGED** ITEMS  &  Adding left out items to stage[perform them before PUSH]: 

`Git reset --soft HEAD^`  //will put HEAD on one previous commit and put all the changes to STAGE area . 
(In case changes were already pushed to remote, you'd have to use: Git pull -> Git mergetool -> Git commit -> git push) 

`Git reset HEAD <FILE_NAME>` //will unstage files  

`Git reset --hard HEAD^` //will put HEAD on one previous commit and remove all changes. 

`Git reset --hard <SHA of the desired commit>` //In case you want to revert back to a commit you deleted through the above command, this will put HEAD to the commit<SHA> mentioned. You might have to do: `git push --force` after that since your branch would have become out of sync with the remote, you can check that by doing `git status`. 


`Git commit --amend -m "Message"`  //will update the stage area with the newly added files. //probably 

## MERGING WITH THE DEVELOP BRANCH: 

1. Pull the develop branch. 

1. Then git checkout your branch 

1. Then git merge develop  OR  **git merge --no-commit <develop>**  //Inorder to merge automatically but no commit. where develop is the branch higher up the stream.

If conflicts exist & asks you to merge manually: 

* $ git mergetool
* Change direction of arrows to decide if u want local OR remote changes or BOTH 
* Go to the red area and Cmd+S to save manually
* Close the MERGE tool from the bottom app bar. 

1. `git merge --abort`  in order to abort the merge. 

Or `git reset --hard`  When merge has already been done and  

If conflict with the Pbxproject then at every place choose the Right side -> Open project -> Manually Add the NEW files which you created apart from the dev. 

https://www.git-tower.com/learn/git/ebook/en/command-line/advanced-topics/merge-conflicts Read it fully 

`Git merge --no-commit <mergeBranch> `

## Git Rebase
`Git checkout main`

`Git fetch --prune`

`Git pull`

`Git checkout <branch>`

`Git rebase -i main`

Edit all commits  except the first, by default pick means it will pick those individual commits and rebase each of them on the main. Therefore,
Rename "pick" to "squash" for all except the first.

`Git push --force`


> ### Issue during GIT Rebase:
* Issue of a bad commit in between:

  Just drop that commit during the interactive rebase. By prefixing "drop"
* When wanting to edit a commit in between commits in scope.

  Squash or pick rest of the commits. But edit - prefix the commit concerned.
  Make changes within files, save and do

  `git add Filename`

  `git status`

  `Git commit --amend`

  For aborting: `git rebase --abort`

## GIT Stash:
* make changes
* `git stash save`
* `git branch xxx HEAD`
* `git checkout xxx`
* `git stash pop`

See Stashes:

`git stash list`
`git stash show`  // files affected
`git stash show -p` // changes in the most recent stash
`git stash show -p 0` // changes in just the named shash 0

## GIT cherry-pick
* Go to the new branch,

* Do: `git cherry-pick -x #Commit`  // -x would preserve some context in git log of where this cherry pick happened etc.

## Git create a successful patch:

`git diff commit_old commit_new > or >> workaround.patch`
 
to apply; be in the repo where patch is applicable

`git apply --ignore-whitespace /path_to_patch/workaround.patch`

## Git lfs:
When there is a very large file > 200Mbs, git will show an error.

You have to create a .gitattributes file in the root of your repo.

do: `git lfs track "myfolder/**"` , it shall be added to that .gitattributes file.
 
`git lfs ls-files`   // will show files being tracked.

`git lfs ls-files --all` // Will show a lot of files some with * some with - . What does that tell?
 
Usually Git lfs stores pointers to files, saved on an lfs server. How do you get files from the server to your local machine?

`git lfs prune`

`git lfs fetch`  // Would download files into .git/lfs/objects.

`git lfs checkout` //would replace pointers to remote objects with actual objects you downloaded.
 
When you start tracking binary files with git lfs, online their symbol changes from BIN to Git lfs.
 
### How to fix a mistake in which you have pushed a large file, before starting to track? 

`git lfs migrate import --no-rewrite --include="path/to/your/file"`

Or better: Create a new branch -> delete THE file and make a commit of it. -> In the next commit re-add it & start to track it. -> Merge those 2 commits into main. 

## GIT Edit file permissions:

View file permissions:

`git ls-files -s <file>`

It will show 100755 which mean 755 (RWX_R-X_R-X)

## MISC. COMMANDS: 

`Git diff` //show unstaged differences since last commit 

### Deleting the .orig files 
cd /your/repo/directory 
find . -name '*.orig' -delete

### Deleting/Replacing files  

Git add * // That's it, no need to remove/delete the files.

### Git Restore files from main:
`git checkout main -- filenAndPath`

## More external resources: 
1. https://github.com/manojmahapatra/git-tips
1. https://education.github.com/git-cheat-sheet-education.pdf 

