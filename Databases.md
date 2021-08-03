Okay hey so here i will show u how 2 setup the Databases
So first of all i would recommend you using [Supabase ](https://supabase.io) because yeah 500 mb free Postgre Storage with fast Servers lol
Second of all this is the most difficult thing in the complete bot so if you think you dont know how to do this feel free to write me [here](https://github.com/antonstech/antonstechbot/blob/main/README.md) :)

The Bot has many Things that need a Postsql Database so i will make a tutorial for everything here
Databases the Bot **needs** to run:

Okay so you need to create a database called "prefixes" with a scheme like this:
```  
    id          bigint
    prefix      varchar
``` 

Optional Functions:
1. Is the Message Log which just saves every message the bot gets in a Server
2. Is the Channel Function where Users can create their own Channels
So for the Message Log you just need a Table Scheme like this which is called "msglog":
```  
    id          bigint
    content     text
    attachment  text
    membername  varchar
    memberid    bigint
    guildid     bigint
    guildname   varchar
    channelid   bigint
    channelname varchar
    time        timestamp 
``` 
And i would also set id as the Primary key

Channel following...

