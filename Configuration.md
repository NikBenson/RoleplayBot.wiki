# Here you will learn how to configure your Bot.

## Values

### botinfo.json
This file is necessary to run the bot.

The obligatory field is the token. this is your personal bot token. You have to let it generate by discord. Please visit [Discord Developer Portal](https://discord.com/developers/) in order to do this.

Optionally you can set the displayed action for the bot by providing a value for either:
* playing
* watching
* listening
* streaming

### gameconfig.json
This file is necessary to run the bot.

**startedAt** is the date when the project started in the format _yyyy-MM-dd HH:mm:ss_.
If it is not specified it will be the date when you started the bot.

**dayLength** is the length of a single in game day in hours. The default value is 24.

**refreshDelay** is the time after which a game time unit passes in hours. The below values will be generated new or pas every time this duration ends.