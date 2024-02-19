## Readthedocs autodoc building

The branches that are automatically built can be set up at:

https://readthedocs.org/dashboard/

(login with kitzeslab account) 

## Release process documentation

Steps for every release

### Run poetry lock
- [ ] Run `poetry lock` to update dependencies

### Update authors/citation
- [ ] Update the author list and copywrite (docs/conf.py and pyproject.toml)
- [ ] update suggested citation (README.md)


### Update version numbers:

- [ ] In develop, update all references to tag/version number (e.g. 0.4.3) throughout the entire repository and push changes to GitHub. (In Atom: Cmd+Shift+F searches all files in the project.) Note that you can’t necessarily do a find/replace all; some references in poetry.lock may refer to version numbers of other packages

Make sure the environment builds in develop using the steps below. If errors are found at any point in the steps below before the final dist/* files are created, fix them in develop then restart steps from here.

### Rerun notebooks:
- [ ] Check out `develop` branch and run all tutorial notebooks. Fix any errors (may need to pull from docs branch) then push a commit with all of the notebooks. 

### Check the documentation:
- [ ] Visit [Develop docs](http://opensoundscape.org/en/develop/) and check that everything looks good, both for Tutorials and API. 
- [ ] Go to the build page, view raw, and search for 'exception' (the docs can build/pass even when errors occur)
- [ ] If you see "No module named x" errors, add the missing packages to `autodoc_mock_imports` list in `/docs/conf.py`, then repeat this process once the docs build
- [ ] If you have changed the URL of any pages, add redirects to these pages where possible. Log into the kitzeslab ReadTheDocs and go to OpenSoundscape > Admin > Redirects and add Page Redirects. For example, if you changed the filename of a tutorial called "old_tutorial.ipynb" to "new_tutorial.ipynb", and the tutorial is located in "docs/tutorials", add a redirect from "/tutorials/old_tutorial.html" to "/tutorials/new_tutorial.html" (note use of .html, not .ipynb, extension)
- [ ] Optional: Build documentation locally (follow steps taken by readthedocs: opensoundscape.org -> build page) - this is useful for debugging issues on readthedocs

### Run poetry build on develop to check that it works

- [ ] Remove any previous dists in the dist/* directory

- [ ] Run poetry build which will create two files in the dist/ directory, which should be named with the correct tag/version number

#### optional: Run tests locally
You could perform them locally to test that tests pass on your local system
> Create a new Python 3.7 (or other version) environment and install pip there (e.g. conda create -n opso_0.4.4_test_env pip python=3.7)
>
> Activate the new environment (make sure no other environments are activated and use which pip to check that your pip belongs to the new environment)
>
> Pip install the wheel file there (e.g. pip install dist/opensoundscape-0.4.4-py3-none-any.whl)
>
> Pip install pytest and run tests to make sure this opso works
>
> run pytest
>
> deactivate this test environment
>
> Delete test env if desired (e.g. conda env remove --name opso_0.4.4_test_env)

### Release Part 1: merge changes from develop into master

- [ ] Create a pull request from develop into master

- [ ] Wait for docs and CI to pass on the pull request

- [ ] Request review by another team member (master is protected so that PRs cannot be merged without approval)

- [ ] 2nd team member: review and, if ready, approve pull request

- [ ] 1st team member: merge from develop into master

- [ ] Wait for the docs and CI to pass on master

### Create the final dist/* files:
On local machine, checkout master and pull in changes

Repeat the steps under “Make sure that the environment builds” section, but under master instead of develop.

If all goes well, the final version of the dist/* files will be generated and can be published with the following instructions.

### Release Part 2: Tag & publish changes (follow the “First time PyPI steps” below if you haven’t done this before):

- [ ] once you are sure that the package is ready to be released, make GitHub release (don't need to include binaries)

- [ ] Make sure that only the two files for this version are in the dist/ directory

- [ ] Use twine to publish on PyPI `twine upload --repository opensoundscape dist/*`

### Clean-up
Merge master  into develop so the development branch is not listed as being “one commit behind master.” As long as nobody has committed to master directly, the two branches should be identical, except for the fact that master just underwent the merge commit with develop.

### First time PyPI steps

Each person only has to do this once

Install twine e.g., `conda install twine`; if you prefer not to have this in your global environment you can probably separately install it in the virtual environment created for testing.

Log into kitzeslab account on PyPI and get token - name it after yourself; make the scope just “Project: opensoundscape”
(Each person only has to do this once) Update your ~/.pypirc with the following info:
```
[distutils]
  index-servers =
    pypi
    opensoundscape

[pypi]
  username = __token__
  password = <PUT YOUR TOKEN HERE>

[opensoundscape]
  repository = https://upload.pypi.org/legacy/
  username = __token__
  password = <PUT YOUR TOKEN HERE>
```