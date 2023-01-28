I've created an events.json file where you can store events into, and I've created a `pokemon_event.py` file to add code for your event. You also have to edit `pokemon_functionality.py` to the `_load_event()` function to load the custom event you made, as well as any other necessary changes depending on the scope of your event.

This is recommended for people with knowledge of Python.

If you have a text channel called `#pokemon`, you can receive the following event notifications.

# Happy Hour Event

I've implemented a **Happy Hour Event** which is supposed to cut down the cooldown by half (by default) and also multiply the shiny pokemon rate by an x multiplier.

`event` - if you want the event on, set this to `true`

`event_start_hour` - the time in a 24-hour clock to start the event. By default it starts at 20, which is 8pm local time

`duration` - duration of the event in seconds. By default it's 3600, which is 1-hour long

`cooldown_divider` - the number to divide the cooldown by. By default it's 2, so it will half the cooldown you set in your `config.json`

`shiny_rate_multiplier` - The multiplier to multiply the shiny rate by

![](https://puu.sh/z6CqP/379f44ad8b.png)

# Night Vendor Event (inspired by Black Desert Online)

The Night Vendor event is an event where a merchant comes to offer you a trade for one of their pokemon for an x number of pokemon from you depending what you set for the `num_pkmn_to_trade` field in events.json. You're also able to re-roll the trade if you don't like what the Night Vendor has to offer. Ideally this Night Vendor is suppose to offer you a higher rate to get a shiny pokemon, but that's up to you when you set it up for your server. Refer to the image below for commands on how to communicate with the night vendor, or use the `!help` menu.

`event` - if you want the event on, set this to `true`

`event_start_hour` - the time in a 24-hour clock to start the event. By default it starts at 21, which is 9pm local time

`duration` - duration of the event in seconds. By default it's 21600, which is 6-hours long

`shiny_rate_multiplier` - The multiplier to multiply the shiny rate by

`trade_limit` - the number of times a trainer is allowed to make a trade with the night vendor

`reroll_count` - the number of times that a trainer is allowed to re-roll what the vendor has to trade

`num_pkmn_to_trade` - number of pokemon the vendor wants from you

![](https://puu.sh/z9aZE/cec0f5b6d4.png)