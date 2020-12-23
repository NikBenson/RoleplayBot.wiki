# Here you will learn how to configure your Bot.

## JSON
Json only contains 2 elements:
* Objects, which are key- value pairs and are notated in _{}_
* Arrays, which are listings and are notated in _[]_

All keys are written in _""_ and are separated from their values by _:_.
All values in arrays are separated by _,_.

Values can be Objects, Arrays, Strings in _""_ and numbers.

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

**refreshDelay** is the time after which a **game time unit(gtu)** passes in hours. The below values will be generated new or pas every time this duration ends.

#### Seasons
Seasons will rotate from the first in the array to the last and start over with the first one. A season will last its **length** in gtu.
The **name** can be queried by commands.
The **lightLevel** will rotate similar to the season. Its **name** can be queried and its **duration** works like the length of the seasons.
**temperatures** and **weathers** are both arrays from combinations of **name** and **probability**. The names can be queried and are choosen every gtu.

## Repeated messages
