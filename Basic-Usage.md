Lets plot our first map! Go to the Camgor directory, and then run the following in your shell.

    python camgor.py -u https://github.com/nodejs/node.git

Here, We are plotting the map for the famous Javascript project Node.js. The http url of the git repository is sent as a command line argument with a `-u` flag, or subsequently `--url` can also be used.

We haven't mentioned the number of users to be searched for, so the default number, 42, are processed.

After the whole processing is finished, a `map.html` file and a `where.data` file is generated. `map.html` is opened in the default browser and then deleted as soon as it is rendered, so there are no side effects in your Camgor directory. `where.data` file can optionally be saved from deletion.

holla , carte générée