### 1. Set up the repository (see GitHub instructions)
### 2. Put your data somewhere

You will also have to make a `.csv` listing of your files--see below for more information about that.

### 3. Make a new .ini file. 

Some guidance on how to make this:

First, copy the default configuration and rename it descriptively, e.g.: ```cp config/openbird.ini ./preprocessing_tests.ini```

#### MongoDB databases
The .ini file specifies what database will be created or used. Within that database, data are stored in collections, the name of which is also specified by this project. 

Be careful you're not overwriting someone else's data--try to pick unique and descriptive names for your DBs and collections. Other than that, a general naming convention: one project should be contained within one database, but different aspects or versions of that project can be put in different collections within that database. 

#### Where are your data?
The `data_dir` is the directory in which your raw data are located. There may be subdirectories beneath it that subdivide the data, but the data are in there somewhere! 

If you want something to happen, you also have to specify one of the following .csv files: `train_file`, `test_file`, `validate_file`, or `predict_file`. 

The first column of this file must contain the paths of all files you're analyzing. Furthermore, these paths must be relative to `data_dir`. Different files have different specifications, for instance a `train_file` contains labels--check out `/home/kitzeslab/Data/nips4b/train.csv` for an example.

### 4. Preprocess & check the results 

Here's an example preprocessing command, run from within the directory that contains `openbird.py`.

```
$ ./openbird.py spect_gen -i detections.ini
```

Use these functions on MongoDB to make sure everything worked alright:

```
$ mongo
> show dbs
> use <your db name here>
> db.<your collection name here>.stats()
```

Note that if your collection name includes a hyphen, you need to use `db.getCollection('<your collection name>').stats()`.

### 5. Use the results