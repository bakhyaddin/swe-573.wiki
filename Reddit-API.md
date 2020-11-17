# Fetching Data via Reddit API

## Code Examples
First of all credentials that are given to use Reddit API need to be provided.  
Reddit uses Oauth2 openId to authenticate users. Hereby **client_id**, **client_secret** are given by reddit dev team and **redirect_url** is created by the use for authentication and sending callback to the redirect_url.  

### Python
A python library called PRAW is used here.  
```
import praw

reddit = praw.Reddit(client_id='clientid',
                     client_secret='secret', password='password',
                     user_agent='userAgent', username='username')
subreddit = reddit.subreddit('python')
```

### NodeJs
A library called SNOOWRAP is used here

source: <https://github.com/not-an-aardvark/snoowrap>