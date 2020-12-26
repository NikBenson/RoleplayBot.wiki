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
If it is not specified it will be the date when you started the bot. please make sure to use **UTC**.

**dayLength** is the length of a single in game day in hours. The default value is 24.

**refreshDelay** is the time after which a **game time unit(gtu)** passes in hours. The below values will be generated new or pas every time this duration ends.

#### Seasons
Seasons will rotate from the first in the array to the last and start over with the first one. A season will last its **length** in gtu.
The **name** can be queried by commands.
The **lightLevel** will rotate similar to the season. Its **name** can be queried and its **duration** works like the length of the seasons.
**temperatures** and **weathers** are both arrays from combinations of **name** and **probability**. The names can be queried and are choosen every gtu.

### welcomemessage.json
This file is optional.

**message** is the message to be send.

**values** is an array of player context commands, which will replace _%s_ in the message.

## Repeated messages
These files have to be located in a folder called RepeatedMessages, which has to be in your config root location.
You have to create a file for every message. The filename is not relevant.

The files JSON needs 5 values:
1. **channel**: The channels id. If developer mode is enabled in your discord settings you can copy the id by right clicking on the channel.
2. **startAt**: The starting time of the first message in _yyyy-MM-dd HH:mm:ss_ format.
3. **timeDelta**: The time between every message in milliseconds.
4. **message**: The message you wish to send. put _%s_ in place for everything you want to replace with the result of a command.
5. **values**: Are an array of (commands without context)[https://github.com/NikBenson/RoleplayBot/wiki/Configuration/_edit#no-context] which will replace all %s from the message. You need one command for every %s.

## Commands
### No context
* **date now**: Queries the current date. You can optionally specify a format by appending it in _""_. The default format is _yyyy-MM-dd_.
* **ingame**: Queries in game data.
  * **day** and **time**: Similar to date now.
  * **season**: Queries the current season.
  * **temperature**: Queries the current temperature.
  * **weather**: Queries the current weather.
  * **lightLevel**: Queries the current light level.
### Player context
* **player name**: Queries the name of the contexts player.