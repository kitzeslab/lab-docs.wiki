# `mongo` shell
Mongo is a nesting structure: many collections can lie within a single database 

```
$ mongo
> help # help for large-scale Mongo methods
> db.help() # help for methods to manage DBs
> show dbs # view all databases
> use <db name> # use a databse
> db.getCollectionNames() # get collection names while using a database
> db.<collection name>.drop() # drop a collection while using a database
> db.dropDatabase() # drop an entire database
```


# `bash` commands

## Moving collections around

### Dumping collection
Dump a collection into the current directory:
```
$ mongodump -d <db_name> -c <collection_name>
```

Dump will be stored in `./dump/<db name>/<collection name>`

Compress the dump to move it easily: (naming convention: <db>-<collection>-<date>)

```
$ tar cvf <name>.tar.gz dump
```


### Loading / restoring a collection
Will automatically try to load to a database & collection with the same name as the one it came from. 
(Or you can specify a new collection name using `-d` and `-c`). If the collection already exists, the `mongorestore` will fail.

```
$ mongorestore -d <new name of database> -c <new name of collection> <.bson file to restore from>
```




