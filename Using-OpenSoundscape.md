# 1. Set up the repository 

If you are a user, you'll want to [clone](https://help.github.com/articles/cloning-a-repository/) the OpenSoundscape repository. If you're a contributor, you'll want to [fork and clone](https://github.com/rhine3/lab-docs/wiki/Using-Git#configuring-a-fork) it.

After getting the code onto your machine, you will need to make sure the code's dependencies are installed.

## TODO: conda version and pip version - Installing packages

### conda version: unsatisfiable error...

### Pip version

```
$ sudo apt-get install libsamplerate0 libsamplerate0-dev
$ sudo $(which pip) install git+https://github.com/gregorias/samplerate
```

And move inside the repo dir, e.g. `~/Repositories/opensoundscape`, to install the other requirements

```
$ sudo $(which pip) install -r requirements.txt
```

On our own computer, we used `pip install --user` to install these programs in `~/.local`.


#### Odds & ends

You'll need to have MongoDB running on your instance as well. See the guide to that if you have trouble with it

Make sure you save your data to an accessible place on your laptop (i.e. somewhere with fast read & write speeds, if you're planning on doing big analyses!).



### 2. Put your data somewhere

You will also have to make a `.csv` listing of your files--see below for more information about that.

### 3. Make a new .ini file. 

Some guidance on how to make this:

First, copy the default configuration and rename it descriptively, e.g.: ```cp config/opensoundscape.ini ./preprocessing_tests.ini```

#### MongoDB databases
The .ini file specifies what database will be created or used. Within that database, data are stored in collections, the name of which is also specified by this project. 

Be careful you're not overwriting someone else's data--try to pick unique and descriptive names for your DBs and collections. Other than that, a general naming convention: one project should be contained within one database, but different aspects or versions of that project can be put in different collections within that database. 

#### Where are your data?
The `data_dir` is the directory in which your raw data are located. There may be subdirectories beneath it that subdivide the data, but the data are in there somewhere! 

If you want something to happen, you also have to specify one of the following .csv files: `train_file`, `test_file`, `validate_file`, or `predict_file`. 

The first column of this file must contain the paths of all files you're analyzing. Furthermore, these paths must be relative to `data_dir`. Different files have different specifications, for instance a `train_file` contains labels--check out `/home/kitzeslab/Data/nips4b/train.csv` for an example.

### 4. Preprocess & check the results 

Here's an example preprocessing command, run from within the directory that contains `opensoundscape.py`.

```
$ ./opensoundscape.py spect_gen -i detections.ini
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