In the home directly lies the `bot_config.json`. This file contains two keys:

`cmd_prefix` - field to set the command prefix to be

`token` - where to enter your bot token into

## Data Folder

In this folder lies the main configs for PokeBot. Going down by order alphabetical order of files, you have:

`events.json` - see [Events Page](https://github.com/kodycode/PokeBot-Python/wiki/Events) for details

`legendary_pkmn.json` - Keeps a list of Legendary Pokemon that you can add/remove

`pokeballs.json` - Keeps a list of emojis to use as Pokeballs when capturing a Pokemon. You can use the pokeballs in the assets folder uploaded to a server of your own that the bot exists in, or use your own customs server emojis. Refer to [this post](https://stackoverflow.com/questions/62844658/discord-bot-embedding-custom-emote-js#:~:text=Go%20to%20your%20server%20where,as%20where%20the%20emote%20is.) to make sense of adding emojis into the list. If you look at `pokeballs_example.json`, the default values in this file are what exists in my server and won't work since your bot isn't in my server to use these emojis. However, this file is here to show how this list should look like.

`trainers.json` - Keeps a record of all trainers and their progress

`ultra_beasts.json` - Keeps a list of all existing Ultra Beasts that you can add/remove
