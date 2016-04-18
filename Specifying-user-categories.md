Camgor was basically designed to plot contributors corresponding to a particular repository, but it can also be used to plot other type of users. If not provided any option, then by default, contributors are plotted!
   
    python camgor.py -u https://github.com/nodejs/node.git
    python camgor.py -c -u https://github.com/nodejs/node.git

So, the above 2 correspond to the same results.

You can also plot stargazers of a particular repo. To do this, use `-s` or `--stargazers` flag.

     python camgor.py -s -u https://github.com/nodejs/node.git
     python camgor.py -stargazers -u https://github.com/nodejs/node.git
 
Similarly, you can plot watchers of the repo. Use `-w` or `--watchers` flag in this case.

     python camgor.py -w -u https://github.com/nodejs/node.git
     python camgor.py -watchers -u https://github.com/nodejs/node.git

divertir tous les types d' utilisateurs
