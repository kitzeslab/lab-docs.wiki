# Set up the repository (see GitHub instructions)
# Put your data somewhere

### Make a new .ini file. 

Some guidance on how to make this:

**MongoDB databases**: one project should be contained within one database, but different aspects or versions of that project can be put in different collections within that database. 

**`data_dir`**: is necessary, and if you want something to happen, you also have to specify one of the following .csv files: `train_file`, `test_file`, `validate_file`, or `predict_file`. In the first column, this file must contain the paths of all files you're analyzing relative to `data_dir`. Different files have different specifications, for instance a `train_file` contains labels. 



# Check the results (see MongoDB instructions)