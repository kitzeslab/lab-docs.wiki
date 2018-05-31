# Gitting started
## Initial setup
Make a GitHub account and make sure you have Git installed on your computer

Make a folder for repositories in your home folder. I call mine `Repositories/`, with a capital R to match 
the syntax of other directories in Linux, Mac, etc.

## Learn the basics

Read [Justin's lesson on Git](http://datasci.kitzes.com/lessons/git/) if you are a first-time user, or need a refresher on how to use Git.

# Our lab workflow
## Forking OpenBird

- `git clone <your fork>` into a nice directory, e.g. directory, e.g. `~/Repositories`
- If the data you need aren't already saved on the laptop, put them in an accessible place
- Get all of the necessary packages:

      $ sudo apt-get install libsamplerate0 libsamplerate0-dev
      $ sudo $(which pip) install git+https://github.com/gregorias/samplerate

  While inside the repo dir, e.g. `~/Repositories/openbird`:

      $ sudo $(which pip) install -r requirements.txt
- Obviously need to have mongo running...


### TODO

## Cloning a repository online
Go to the repository's main page and click the green "clone or download" button.
Copy the URL.

Switch into the directory where you store your repositories, then clone the repository:

```
$ cd ~/Repositories
$ git clone https://github.com/rhine3/openbird.git
```

## Maintaining your repositories
To commit to your own repositories

## Maintaining forked repositories
If you want to contribute to a larger project, you will typically fork the project
and work on a clone of your fork on your own computer.

You both have to keep up to date with any changes the original project, aka the "upstream," 
makes, as well as request that the upstream use your changes, aka a "pull request."

### Configure a remote for a fork
(Adapted from [this article](https://help.github.com/articles/configuring-a-remote-for-a-fork/).)
Right after you clone your fork, you should also configure the remote (i.e., online) location 
for the upstream repository. While in the directory for the repository,

View your fork's current remotes
```
$ git remote -v
origin  https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)
origin  https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)
```

Specify a new remote upstream repository

```
$ git remote add upstream https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git
```

Verify the changes have been made

```
$ git remote -v
origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)
origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)
upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (fetch)
upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (push)
```

### Pulling upstream changes
(Adapted from [this article](https://help.github.com/articles/syncing-a-fork/).)
You may want to keep your project up-to-date with any changes made to the original project,
e.g. if the upstream is maintained by your collaborators.

From within the repository you want to update, fetch the upstream changes.
This command stores all of the upstream repository's new commits in
a branch on your local machine, `upstream/master`.

```
$ git fetch upstream
remote: Counting objects: 72, done.
remote: Compressing objects: 100% (19/19), done.
remote: Total 72 (delta 34), reused 60 (delta 33), pack-reused 11
Unpacking objects: 100% (72/72), done.
From https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY
 * [new branch]      master     -> upstream/master
```

You've collected these changes into `upstream/master`, but you want
to merge them into your local `master` branch. So, switch to your `master` branch,
if you're not in it already. (If you are already in it, git will tell you so.)

```
$ git checkout master
Switched to branch 'master'
```

Finally, merge the changes into your local branch.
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
Finally, merge these changes onto your remote.

```
$ git push
```


## Submitting a pull request

If this is an ongoing bug fix or new feature implementation, use a separate, descriptively named branch. 
This helps:
* Keep track of all the changes happening in one project
* Allow for testing of the feature/fix while keeping a standard version of the code around

This command will switch to that branch, making it if it's not already made:

```
$ git checkout -b <branch_name>
```


(Use `git branch` to check the available branches and which one you're currently on, if you're not sure.)

Then add the changes that are relevant to that branch and commit them with 
a descriptive message.

```
git add <files_you_modified>
git commit -m "<descriptive_message>"
```

Finally, push while signifying the origin was the aforementioned branch.
```
git push origin <branch_name>
```

Then go to your fork and submit the PR.

Once the feature is complete or the bug is fixed, you can delete your feature branch.
