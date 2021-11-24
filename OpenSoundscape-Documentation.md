## Notes on OpenSoundScape documentation
for now, this is just a couple reminders of bug fixes. might become more of a guideline document eventually. 

### Building the docs locally
Follow the steps listed in the ReadTheDocs build page. This will include
- making a fresh clone of opensoundscape git repo
- creating a new environment (its ok to use conda instead of virtualenv to make the new environment)
- installing the packages that readthedocs installs 
- Installing packages from /docs/requirements.txt. The requirements.txt only has a few docs-specific requirements. Syntax may need to be modified for pip install:
`python -m pip install --upgrade --no-cache-dir mock==1.0.1 pillow==5.4.1 "alabaster>=0.7,<0.8,!=0.7.5" commonmark==0.8.1 recommonmark==0.5.0 "sphinx<2" "sphinx-rtd-theme<0.5" "readthedocs-sphinx-ext<2.2"` will work on mac, note the quotation mark placements. 
- build the docs with sphinx. 

Copy all commands from readthedocs build page, but some may need to be edited, as with the pip install above. 


### Docs fail to import new dependency
- if you add new dependencies to OpenSoundscape, you may need to list them in /docs/conf.py in the list autodoc_mock_imports=[...]. The syntax expects the name used to import the package, not the pip install name or package name. For instance, `pywt` rather than pywavelets or PyWavelets. 

