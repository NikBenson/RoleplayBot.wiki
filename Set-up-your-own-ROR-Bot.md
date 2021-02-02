This guide will walk you through setting up a discord bot with this module management system namely ROR Bot.

1.  The first step is to set up the Bot in the [Discord Developer Portal](https://discord.com/developers/applications)  
    You will be prompted to log in with your Discord credentials. When you are logged in you should find a panel called **Applications**. In this panel, you have to click on **New Application**. Afterwards you can enter the name of your Application and click on **Create**.  
    In the **Bot** tab you will be able to Add a Bot with a click on the **Add Bot** button. By now the API is ready to go. You can configure it at your needs. Depending on your modules you have to enable **PRESENCE INTENT** or **SERVER MEMBERS INTENT**.  
    Finally you may add the bot to your server by modifying the following link:
    >   [https://discord.com/oauth2/authorize?client_id=<Bot_Client_ID>&scope=bot&permissions=0]()

    All you have to do is click on the link after replacing **<Bot_Client_ID>** witch you will find in the general information panel.

2.  The second step is to set up our software on your server.  
    All you need is to download the [RoleplayBot.jar](https://github.com/NikBenson/RoleplayBot/raw/main/build/RoleplayBot.jar) and place it on your server.

3.  Now you have to create a basic configuration for ROR Bot.  
    The minimal file structure is:

    +-botinfo.json  
    +-modules  
    +--EXAMPLE_MODULE.jar  
    +-guilds  
    +--GUILD_ID  
    +---modules.json  
    
    The important file is botinfo.json. In this file you will set the global settings for your Bot. It should look something like this:
    ```js
    {
        "token": "<YOUR_BOT_TOKEN>",
        "prefix": "<YOUR_COMMAND_PREFIX>"
    }
    ```
    Please replace <YOUR_COMMAND_PREFIX> with the command prefix you want and <YOUR_BOT_TOKEN> with the bot token from the Bot panel at the [Discord Developer Portal](https://discord.com/developers/applications).

4.  At last you have to start the Bot.  
    Just run `java -jar /path/to/RoleplayBot.jar /path/to/configuration/directory/`. Now you are ready to go.