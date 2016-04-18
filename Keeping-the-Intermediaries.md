In case you are interested in keeping the intermediate files for any further use of your choice, you can explicitly mention your choice using some dedicated flags.

You can use `-d` or `--keep-database` flag to leave the database untouched, which is by-default deleted. This is a [sqlite3](https://www.sqlite.org/) database which is stored as `coordinates.db` on your file system.

The database contains 2 fields, `address` and `geodata` placed inside the `Locations` table. `geodata` is a json object and contains a lot of information including the latitudes and the longitudes of the corresponding `address`. Both `address` and `geodata` are of type string when stored in database.

utiliser à bon escient
