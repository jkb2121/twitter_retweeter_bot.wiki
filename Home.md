# Welcome to the twitter_retweeter_bot wiki! #

### Introduction ###
I'm using Python, Python Twitter API and Tweepy API.  I'm also kind of a Python n00b, so I'm using this project to figure stuff out.

### What we're doing here ###
Basically, we're reading the live twitter stream for a specific hashtag, then have a twitter user retweet those tweets containing the hashtag.

### Setup ###
Your mileage may vary, and there are probably better ways to do this, but this is what I did:
* apt-get install python python-pip
* apt-get install python-twitter
* apt-get install python-tweepy
* pip install twitter



### History: ###
The idea here is that we can provide value to the twitter users in Connecticut who are also fans of local stand-up comedy. A band of local comedians started using a specific hashtag in their posts.  We created a twitter account to retweet those posts, creating a central account for Connecticut Comedy fans to subscribe to that can be a jumping off point for fans who want to know more about local comedy events, but don't know all of the local stand-up comedy names to follow.

### Some TODO's: ###
* Blacklist:  Basically if a twitter name is in an array of blacklisted twitter names, don't retweet it.
* Whitelist:  Depending on whether this bot gets abused, we may set up a whitelist so that only approved people's tweets will be retweeted.  Presently, we assume that all people are good and pure--this is probably a bad assumption. :)
* Use pip instead of apt to set up the dependencies.
