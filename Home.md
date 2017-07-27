# Welcome to the PADME_LEteam_Analysis wiki!

This repository is a test repository to exercise the use of GitHub. The code is not official and not meant to compile, build or run correctly. 

 
## Basic instructions on how to use GitHub. 
Steps to be followed: 
* create your personal account on GitHub https://github.com
* ask E. Leonardi to become a member of the Developers team of the Git Organization "PADME-Experiment" (https://github.com/orgs/PADME-Experiment/dashboard)
* ask S. Spagnolo to become a member of the LE-developer team of the Git Organization "PADME-Experiment" (https://github.com/orgs/PADME-Experiment/dashboard)
* associate a sshkey [for connections through your afs account and/or for connections through your laptop/desktop] to your Git account (from your icon/avatar click on settings and follow "SSH and GPG keys"; follow the instructions written there);
   * this is necessary in order to be able to copy locally the code and to propagate (push) your changes to the code in the repository

A list of useful Git commands: 
* git clone ssh://git@github.com/PADME-Experiment/padme-fw
   * clone the repository (includes all branches) padme-fw (accessible on the web at https://github.com/PADME-Experiment/padme-fw)
* git checkout feature/targetdigi
   * switch your local code (by default = code in the branch master) to the code in the branch feature/targetdigi
* git clone ssh://git@github.com/PADME-Experiment/LE_team_analysis
   * clone the repository (includes all branches) LE_team_analysis (accessible on the web at https://github.com/PADME-Experiment/LE_team_analysis)
* git clone ssh://git@github.com/stefaniaspagnolo/PADME_LEteam_Analysis 
   * clone the repository (includes all branches) PADME_LEteam_Analysis (accessible on the web at https://github.com/stefaniaspagnolo/PADME_LEteam_Analysis)
* git config --list
   * show configuration options
* git status 
   * show the branch you are on and how much does it differs with respect to the corresponding remote
* git diff develop master
   * show diffs between two (local) branches; you fist must have checked them out
* git branch
   * show the (local) branches
* git branch feature/addTDigis
   * create the (local) branch feature/addTDigis
* git push origin develop
   * push the (local) branch develop to the remote repository (create the remote branch)
* git branch -d develop
   * delete the (local) branch develop
* git remote
   * show the "name" of the remote repository being used
* git remote -v 
   * show the "name" and URL of the remote repository being used
* git pull 
   * update the local branch with changes undergone in the remote corresponding branch & merge with the local code; it's a combination of fetch + merge;
   * NOTE: in principle git pull syntax is 
_git pull [options] [_repository_ [_refspec_]]_
you get _repository_ from the "name" of the remote (given by git remote) and _refspec_ is the name of the branch you are working on 
* git push 
   * push the local code (already committed to the local repository) to the remote branch/repository
   * NOTE: in principle git push syntax is 
_git pull [options] [repository [refspec​]]_
you get _repository_ from the "name" of the remote (given by git remote) and _refspec_ is the name of teh branch you are working on

## Typical Use Cases 

I clone the repository, I checkout (switch) to a given development branch (branchInLocalUse) and I develop new code locally, pushing from time to time to the corresponding branch in the remote repository. 

In the meantime,  the master branch is updated by other developers; I can "git pull origin master" to incorporate (fetch and merge) the changes in the master branch with my code(which is aligned with the remote branch). 

I can push origin develop to propagate the local status of the code to the remote branch (i.e. the remote branch will now incorporate the changes produced earlier in master). Then I can (from the web) open a pull request (request for merging the remote branch branchInLocalUse with the remote master branch); The manager can accept the pull request => the new code in the branchInLocalUse is incorporated into the master branch; the manager can remove the remote branch branchInLocalUse. With "git branch -d branchInLocalUse" I remove the local copy of the branch (after switching to master). I update the local version of master with "git pull origin master".
 
 
## Useful links 
*Git User Manual*: https://git-scm.com/docs