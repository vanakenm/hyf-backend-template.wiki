Sometime for some reasons you need to move a repository from one GitHub account to another. Two main options

# Preparation

Make sure all the code is committed & pushed (at least on branches).

# Option 1: Transfer

If the person that own the code is available, they can simply go to the repo settings, bottom of the page "Transfer Ownership" and type the username of the recipient (that will need to accept).

Once accepted, repo is transferred and GitHub is smart enough to "route" any push toward the new repo (so no change for other users.

# Option 2: Push to new repo

This can be done by anyone with read access to the repository, but requires a bit more work.

## Create new repo (one person)

Create empty new repos (back+front) using GitHub.
 
## Get the last version locally (one person)

    git pull 

on both repos, don't specify a branch so that you get everything

## Update remote (one person)

The "remote" is the repository on GitHub that you push to - we need to change it to the new repo (on back & front)

We need to remove the link to the old repo:

    git remote remove origin

Then add the new

    git remote add origin git@github.com:USERNAME/REPONAME.git

Replace USERNAME & REPONAME by the name of the user & repo you just created

We can now push everything there

   git push origin

Check on GitHub that everything is there

## Update the remote (all other team members)

Everyone in the team need to update the remotes ie:

We need to remove the link to the old repo:

    git remote remove origin

Then add the new

    git remote add origin git@github.com:USERNAME/REPONAME.git

Again, remenber you have both a backend and a front end. If this is not done, the "push" are going to continue to go to the old GH (if this happens, you can still fix the remote then push again, no worries).