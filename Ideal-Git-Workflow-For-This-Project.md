Change directory to the root directory where the hidden .git file is for a codebase.  Start by pulling the latest code from either the master branch, or whatever branch the group is working on at the time (replace master with branch_name):

`git checkout master`  
`git pull origin master`  

Unless you actually want to edit master, create a new branch and switch to it.  This is not necessary if you are already on a development branch:

`git branch new_branch_name`  
`git checkout new_branch_name`  

After making the edits you want, add changes to the stage, and commit.  You can add all files with:

`git add .`

Or add individual files with:

`git add file_name`

Since we are passing around a project file, for now it might be a good idea to close XCode, then commit:

`git commit -m "Commit Message Required"`  

Now that the files are committed, push them to a remote branch.  If you are making a new branch, you will need to set the upstream branch, otherwise you can omit that flag:

`git push --set-upstream origin new_branch_name`  

You can also use `-u` for the upstream flag.  Now that branch should be on the remote.  You can either make a pull request here, or continue to work on you dev branch.  There is almost no good reason to work on the master and push to it!
