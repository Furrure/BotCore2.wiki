# BotCore 2

## Initial information

BotCore is python based, and is tested and verified for python 3.6 and above. BotCore starts by loading a profile, which is a folder that exists in the same directory unless otherwise stated. This folder contains configuration options, plugins, storage, and logs. BotCore 2 is NOT yet backwards compatible with BotCore 1

## Initial Startup

BotCore runs independently as a single python file, and requires nextcord (An automated installer will soon exist for BotCore). Upon startup, BotCore will ask for a profile name. Enter the name of the folder, and BotCore will automatically create and populate the folder. If you do not want it to prompt you upon startup, you can specify the profile name using the “-f <foldername>” option. If the folder exists in another directory, you can specify which directory that is using the “-w <directory>” command line option.

## Folder Hierarchy
```
YourBot
├── Apps - Will be supported in the future - using the bot as a shell, running an application within this folder will pipe the │ │          input and output through here
├── Extensions - Your plugins/extensions go here
├── Storage - This is where the bot/plugins store pickled objects for different scopes
│   ├── BotStorage
│   ├── ChannelStorage
│   ├── GuildStorage
│   └── UserStorage
├── authority.txt - lists of user ids that have elevated privileges with the bot 
├── bot_log.log - The bots log
├── callsign.txt - a list of prefixes that the bot will respond to, it is not case sensitive, and is flexible with whitespace
├── channel.txt - Not implemented, originally intended as a channel limiter for messages
├── command_blacklist.txt - list of commands that are blocked for users that do not have elevated permissions with the bot
├── help.txt - Not currently implemented, displays with a help command if no help command is within the extensions
├── intents.txt - list of required intents by the bot
└── token.txt - Place the tokens here
```
