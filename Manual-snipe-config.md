necrobot version > 1.0.0.30 support manual snipe , which is suite for everyone who don't want to setup auto snipe.

What it does?

Your bot is running , you will visit website mygoposnipers.com and looking for good pokemon, then if you want bot cach him just click on him, that all. but before this magic can happen, you need to do a very simple setup.

- Generate you unique ID, Unique ID is the id that bot use to identify who are you. You can using 1 ID share with all other instance of bot running (which is great , you click one and all your bot will catch him, nice isn't )
 Unique ID is a unique string you can use your personal email, phone, whatever string you think it is unique and only you know. I recommend to generate 1 UUID from here 

https://www.guidgen.com/

OR 
https://www.uuidgenerator.net/

OR https://www.guidgenerator.com/online-guid-generator.aspx

Next steps, you need to have a version of bot > 1.0.0.30 to have the new feature. Setup bot with the UUID you generate above in config.json as below

```
"DataSharingConfig": {
    "EnableSyncData": true,
    "AutoSnipe": true,
    "DataServiceIdentification": "ca32d7dc-4443-4602-a568-2aa5887c8ba8 - this is the id you generate step 1",
    "DataRecieverURL": "ws://necrosocket.herokuapp.com/socket.io/?EIO=3&transport=websocket"
  },

```

This manually mode even work with autosnipe just, so you can leave autosnipe trur or false doesn't matter. But you need turn on data sync EnableSyncData has to b set to TRUE

Step 3: Go to mypogosnipers.com, then go to setting change sniper mode to use build in sniper and use the UUID you generate and set in the data service Identification, save setting and you are all good

[Imgur](http://i.imgur.com/PAHeaHd.png)
![](http://i.imgur.com/PAHeaHd.png)

Step 4 : Click on any pokemon to verify that is work, you will see a notification message when you click on pokemon and the console message in bot.
![Imgur](http://i.imgur.com/ik3AyGh.png)

Step 5: Hunting as many as pokemon you want



