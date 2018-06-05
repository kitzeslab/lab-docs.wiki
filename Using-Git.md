# Table of contents
* [Initial setup](#initial-setup)
* [Forking a repository](#forking-a-repository)
* [Set up OpenBird on a computer other than `phoebe`](#external-setup)
* [Pull upstream changes](#pull-upstream-changes)
* [Branches and pull requests](#branches-and-pull-requests)



# Initial setup
[back to top](#table-of-contents)

Make a GitHub account and make sure you have Git installed on your computer

Make a folder for repositories in your home folder on whatever place you're setting up Git--for instance, you'll probably want to set up some repositories on `phoebe`. 

I call my repo folder `~/Repositories` with a capital R to match 
the syntax of other user home directories in Linux, Mac, etc.

## Learn the basics

Follow [Justin's lesson on Git](http://datasci.kitzes.com/lessons/git/) if you are a first-time user, or need a refresher on how to use Git.

Our lab workflow is called the fork-pull request workflow. For a quick reference to this style of using Git, see [here](https://github.com/susam/gitpr). A more detailed reference follows below.

# Forking a repository
[back to top](#table-of-contents)

The fork-pull workflow starts with a fork. For our lab projects, you'll create a fork of OpenBird by forking either Tessa's or Barry's repository. (If you're not sure which one to fork, ask Tessa.) 

#### Clone fork
Go to the repository's main page and click the green "clone or download" button.
Copy the URL. Then clone the repository locally into your preferred directory, e.g. `~/Repositories`:

```
$ cd ~/Repositories
$ git clone https://URL-to-your-fork
```

#### Configure upstream remote
Right after you clone your fork, you should also configure the remote (i.e., online) location 
for the upstream repository, i.e. Barry's or Tessa's, whichever repo you forked from.

Run this command to view your fork's current remotes. If the upstream remote hasn't been configured,
the command will produce this output: 
```
$ git remote -v
origin  https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)
origin  https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)
```

Go to the upstream repo on GitHub.com and click the green "clone or download" button to copy the link.
Then run this command to add the upstream:

```
$ git remote add upstream https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git
```

Verify the changes have been made:

```
$ git remote -v
origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)
origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)
upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (fetch)
upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (push)
```

# External setup 
[back to top](#table-of-contents)

The next steps are already complete on `phoebe`, and don't need to be redone unless you're planning to run the code on another computer. If you're not running OpenBird on a computer other than `phoebe`, you can skip this section.

#### Installing packages
OpenBird has some dependencies that you'll need to get. These are already installed on `phoebe`, but 

```
$ sudo apt-get install libsamplerate0 libsamplerate0-dev
$ sudo $(which pip) install git+https://github.com/gregorias/samplerate
```

And move inside the repo dir, e.g. `~/Repositories/openbird`, to install the other requirements

```
$ sudo $(which pip) install -r requirements.txt
```

#### Odds & ends

You'll need to have MongoDB running on your instance as well. See the guide to that if you have trouble with it

Make sure you save your data to an accessible place on your laptop (i.e. somewhere with fast read & write speeds, if you're planning on doing big analyses!).


# Pull upstream changes
[back to top](#table-of-contents)

(Adapted from [this article](https://help.github.com/articles/syncing-a-fork/).)
You will likely want to keep your project up-to-date with the upstream, as it may include helpful bug fixes and features. 

#### Fetch upstream changes
From within the directory of the repository you want to update,
"fetch" the upstream changes. This command creates a branch, `upstream/master`, on your local machine, in which all of the upstream repositories new commits are stored.

```
$ git fetch upstream
remote: Counting objects: 72, done.
remote: Compressing objects: 100% (19/19), done.
remote: Total 72 (delta 34), reused 60 (delta 33), pack-reused 11
Unpacking objects: 100% (72/72), done.
From https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY
 * [new branch]      master     -> upstream/master
```

#### Merge the changes
You've collected these changes into `upstream/master`, but you want
to merge them into your `master` branch. So, switch to your `master` branch,
if you're not in it already. (If you are already in it, git will tell you so.)

```
$ git checkout master
Switched to branch 'master'
```

Finally, merge the changes into your local branch with `git merge upstream/master`.
One of two things can happen here, depending on whether or not you have made
commits locally that aren't in the upstream branch.

If you have local commits, git will merge the changes with your branch:
```
$ git merge upstream/master
Updating a422352..5fdff0f
Fast-forward
 README                    |    9 -------
 README.md                 |    7 ++++++
 2 files changed, 7 insertions(+), 9 deletions(-)
 delete mode 100644 README
 create mode 100644 README.md
```

If your local branch didn't have any unique commits, Git will instead perform a "fast-forward":

```
$ git merge upstream/master
Updating 34e91da..16c56ad
Fast-forward
 README.md                 |    5 +++--
 1 file changed, 3 insertions(+), 2 deletions(-)
```

This could be a LOT of changes, depending on how much has happened upstream!

#### Push the changes
Now that your local repository is updated, update your repository on GitHub.com as well:

```
$ git push
```


# Branches and pull requests
[back to top](#table-of-contents)

If you're working on an ongoing bug fix or new feature implementation, use a separate, descriptively named branch. 
This helps to:
* Keep track of all the changes happening in one project
* Allow for testing of the feature/fix while keeping a standard version of the code around

#### Check what branch you're on

This checks the available branches and lets you know which one you're on.

```
$ git branch
```


#### Create a branch and/or switch to it

```
# Create and switch to branch
$ git checkout -b <new_branch_name>

# OR: switch to a branch that's already created
$ git checkout <branch_name>
```


#### Add relevant changes 
Then add the changes that are relevant to that branch and commit them with 
a descriptive message.

```
$ git add <files_you_modified>
$ git commit -m "<descriptive_message>"

# push while signifying origin was the branch
$ git push origin <branch_name>
```

#### Submit pull request
Then go to your repository on GitHub, switch to the branch using the drop-down menu, and submit the pull request.

#### Delete pull request after merge
Once the pull request is merged, you can delete your feature branch:

```
$ git checkout master

# delete local branch
$ git branch -D <branch_name>

# delete remote branch
$ git push -d origin <branch_name>
```
