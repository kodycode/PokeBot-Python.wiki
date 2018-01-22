I've created an events.json file where you can store events into, and I've created a `pokemon_event.py` file to add code for your event. Currently I've implemented a **Happy Hour Event** where inside the events.json, and its code in `pokemon_event.py` that you can follow and get the idea of. You may also have to edit `pokemon_functionality.py` depending on the scope of your event. You're given the following parameters for **Happy Hour** in events.json:

`event` - if you want the event on, set this to `true`

`event_start_hour` - the time in a 24-hour clock to start the event. By default it starts at 20, which is 8pm local time

`duration` - duration of the event in seconds. By default it's 3600, which is 1-hour long

`cooldown_divider` - the number to divide the cooldown by. By default it's 2, so it will half the cooldown you set in your `config.json`

`shiny_rate_multiplier` - The multiplier to multiply the shiny rate by

If you have a text channel called `#pokemon`, you can receive event notifications.

![](https://puu.sh/z6CqP/379f44ad8b.png)

Ideally, I'd like an easy event configuration where you can just add whatever event you want in events.json and be done with, but that will have to come later.