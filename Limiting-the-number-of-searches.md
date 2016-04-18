You can specify the number of users to be searched for. Use the `-n` flag or the `--number`, followed by the number of usernames you want to query. For instance,

    python camgor.py -n 70 -u https://github.com/facebook/react.git
    python camgor.py --number 70 -u https://github.com/facebook/react.git

It should be noted that this number denotes the number of users fetched from the Github API, and does not specify the number of user locations plotted on the World map. This is because some users may not have preferred to disclose their locations on their Github account. The things get even worse when they mention fake locations, which are impossible to track!

Camgor makes queries to the Github's API in bunch of 100 users, i.e. it fetches 100 usernames in a single request, so if `n` usernames are mentioned in the flag, then `ceil(n/100)` requests are made just to fetch list of usernames.

avec plus de nombre est moins de vitesse
