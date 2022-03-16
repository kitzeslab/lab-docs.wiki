for now, this is just a compilation of reminders, code snippets, and bug fixes. It might become more of a guideline document eventually. 

## Editing Modules and Dependencies

### Adding a dependency or modify dependencies
- modify the `pyproject.toml` file or use the `poetry add ...` command 
- run `poetry update` then `poetry install` (this will automatically update the `poetry.lock` file, which you should not modify directly
- resolve any issues reported by poetry
- run pytest to check for anything broken

### Changing supported Python versions
- modify the `pyproject.toml` file
- change all references to supported Python versions in documentation

### If you add a module or change the name of a module
- edit `/opensoundscape/__init__.py` to reflect all top-level modules
- additionally, edit the `__init__.py` file in any submodule whose modules have changed


## Preparing and building OpenSoundScape Documentation


### Building the docs locally
Follow the steps listed in the ReadTheDocs build page. This will include
- making a fresh clone of opensoundscape git repo
- creating a new environment (its ok to use conda instead of virtualenv to make the new environment)
- installing the packages that readthedocs installs 
- Installing packages from /docs/requirements.txt. The requirements.txt only has a few docs-specific requirements. Syntax may need to be modified for pip install:
`python -m pip install --upgrade --no-cache-dir mock==1.0.1 pillow==5.4.1 "alabaster>=0.7,<0.8,!=0.7.5" commonmark==0.8.1 recommonmark==0.5.0 "sphinx<2" "sphinx-rtd-theme<0.5" "readthedocs-sphinx-ext<2.2"` will work on mac, note the quotation mark placements. 
- build the docs with sphinx. 

Copy all commands from readthedocs build page, but some may need to be edited, as with the pip install above. 


As of opso 0.6.1 on March 16 2022, this works for me (Sam) on my laptop running OSX 10.15:

```

mkdir opso_docs
cd opso_docs
git clone --no-single-branch --depth 50 https://github.com/kitzeslab/opensoundscape.git .
git checkout --force origin/develop
ls
git clean -d -f -f

conda create -n docs_develop python=3.7
conda activate docs_develop
which python
python -m pip install --upgrade --no-cache-dir pip setuptools<58.3.0
python -m pip install --upgrade --no-cache-dir mock==1.0.1 pillow==5.4.1 "alabaster>=0.7,<0.8,!=0.7.5" commonmark==0.8.1 recommonmark==0.5.0 "sphinx<2" "sphinx-rtd-theme<0.5" "readthedocs-sphinx-ext<2.2"
python -m pip install --exists-action=w --no-cache-dir -r docs/requirements.txt
cat docs/conf.py
cd docs
python -m sphinx -T -E -b html -d _build/doctrees -D language=en . _build/html
```

### Docs fail to import new dependency
- if you add new dependencies to OpenSoundscape, you may need to list them in /docs/conf.py in the list autodoc_mock_imports=[...]. The syntax expects the name used to import the package, not the pip install name or package name. For instance, `pywt` rather than pywavelets or PyWavelets. 
