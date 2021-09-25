Welcome to the script.reddit.reader wiki!

You can [authorize](https://github.com/reddit/reddit/wiki/oauth2) your copy of reddit.reader to your reddit account. Basically you can setup your copy of the add-on to browse private subreddits that your reddit account has access to. 

First, go here to allow the add-on. Note that it is asking for read and subreddit permissions. And that these permissions are permanent(you do not need to do these steps every hour).

https://www.reddit.com/api/v1/authorize?client_id=ZEbDJ5DUrguDMA&response_type=code&state=RS&redirect_uri=http://localhost:8090/&duration=permanent&scope=read,mysubreddits


![click allow to let reddit.reader use your account](http://imgur.com/SzmxMu8.png)
The above image is just an example. Read the actual text presented by the link above.
If you agree to this request, click on 'Allow'

You will be redirected to a website on your computer that most likely doesn't exist.
![error](http://imgur.com/NUGurA2.png)

Copy the hilighted code into your kodi settings. 
**Do not include the #_ characters at the end**
![copy the code into kodi](http://imgur.com/dhZa6qf.png)

_If you don't have a keyboard handy, An android app called Kore allows you to 'Send text to media center'. Email yourself a copy of the code and copy/paste this code into the 'Send text to media center' in Kore._

**Click on 'OK' to save the setting first.**

Open the settings again and click on 
[Click here to get Refresh Token with valid code]

The add-on will connect to reddit to get the actual codes needed to access your account. 

If everything is successful, you will see the Refresh Token, Access Token, Scope and Expires filed filled up. 

**Click on 'OK' again to save the setting.**

The add-on can now access subreddits that your reddit account can.
If you no longer want the add-on to have this permission anymore, click on [Revoke refresh Token]
Once the token is revoked, the code you entered is no longer valid and will need to get a new code. 








