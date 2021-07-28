Okay hey so here i will show u how 2 setup the Databases
The Bot has 2 Things that need a Postsql Database but both are optional 
1. Is the Message Log which just saves every message the bot gets in a Server
2. Is the Channel Function where Users can create their own Channels
So for the Message Log you just need a Table Scheme like this:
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

