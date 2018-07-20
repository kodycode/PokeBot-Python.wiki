You can set the command prefix to whatever you want in the configs, but for this page we'll just go with `!` as the command prefix.

Every **%** or **x** value is based on the default configs.

## Daily

Type `!daily` or `!d` to get a lootbox and a daily token.

## Daily Token Shop

(Had the bot prefix to `p.` at the time so disregard that for whatever prefix you choose)

![](https://puu.sh/Aku5d/e787b1d40f.png)

To open up the daily token shop, simply type `!shop i`

To buy something from the shop, type `!shop b <item number>`

## Gift

The bot owner can give out gifts to the users within the server (See [config page](https://github.com/kodycode/PokeBot-Python/wiki)).

On the user's part, to claim their compensation, type `!gift.`

## Catching pokemon

To catch a pokemon, type `!catch` or `!c`.

![test](https://github.com/kodycode/PokeBot-Python/blob/master/example_gifs/catch.gif?raw=true)

If you make a text channel called `#special`, you can have trainers who've caught a legendary or ultra beast broadcast their catch within this text channel as they catch the pokemon.

![test](https://github.com/kodycode/PokeBot-Python/blob/master/example_gifs/catch_legendary.gif?raw=true)

With shiny pokemon, create a text channel called `#shiny`.

## Hatching pokemon

When you get an egg, you're able to hatch it. To hatch a pokemon, type `!hatch` or `!h`. Going by the default settings, you have a **6x** chance of getting a shiny pokemon when you hatch a pokemon.

![test](https://github.com/kodycode/PokeBot-Python/blob/master/example_gifs/hatch.gif?raw=true)

## Fusing pokemon

If you have specific forms of a pokemon, you're able to fuse all these forms in order to obtain the original pokemon. Type `!fuse` along with the pokemon you wish to fuse all forms of.

For pokemon with more than 5 forms, you can simply just fuse 5 types of the pokemon to get the original.

`i.e. !fuse arceus arceus-dark arceus-bug arceus-water arceus-fire arceus-flying`

(More than one of the same type can be used)

In this example, given that the trainer has all the castform-types, you can fuse them to get the original.


![test](https://github.com/kodycode/PokeBot-Python/blob/master/example_gifs/fuse.gif?raw=true)

## Exchanging pokemon

You can exchange 5 pokemon for one with a **5x** shiny chance to be a shiny pokemon. Type `!exchange` or `!e` with the names of 5 pokemon after the command with spaces between each name.

![test](https://github.com/kodycode/PokeBot-Python/blob/master/example_gifs/exchange.gif?raw=true)

## Lootboxes

With each catch the trainer makes, they have a chance to get a lootbox. By default, the chances to get a lootbox is **10%**. Within that **10%**, you can get either a bronze, silver, gold, or legendary lootbox. To get a bronze lootbox is a **5%** chance, silver is **2.5%**, gold is **1.5%**, and legendary is **1%** (Again, default % values).
A Bronze lootbox consists of - all pokemon except legendaries and ultra beasts
A Silver lootbox consists of - all pokemon except ultra beasts
A Gold lootbox consists of - all pokemon
A Legendary lootbox consists of - only legendaries and ultra beasts

To open a lootbox, simply type the `!open` or `!o` command and also specify the lootbox you want. You have 4 choices:<br>
**b** - bronze<br>
**s** - silver<br>
**g** - gold<br>
**l** - legendary<br>

An example of this command would be:
`!open legendary` or
`!o l`

![test](https://github.com/kodycode/PokeBot-Python/blob/master/example_gifs/open.gif?raw=true)

Lootboxes also come with a **4x** shiny chance.

If you want to see your lootbox inventory, type:
`!loot` or `!l`

![test](https://github.com/kodycode/PokeBot-Python/blob/master/example_gifs/loot.gif?raw=true)

## Pokemon Inventory

To see your pokemon inventory, type `!inventory` or `!i`. This will display the first page.

If you want to go to the next page, simply type the page number you want to go to after typing the command. For example, `!inventory 2` or `!i 2` to go to page 2.

![test](https://github.com/kodycode/PokeBot-Python/blob/master/example_gifs/inventory.gif?raw=true)

## Releasing pokemon

To release a pokemon you don't want, type `!release` or `!r` along with the pokemon name you want to release. If you'd like to release more than one pokemon, you can specify a quantity after the pokemon name.

![test](https://github.com/kodycode/PokeBot-Python/blob/master/example_gifs/release.gif?raw=true)

## Profile 

To see the profile of a user, type `!profile` or `!p` along with the mention of a user.

![test](https://github.com/kodycode/PokeBot-Python/blob/master/example_gifs/profile.gif?raw=true)

## Rankings

To see top 10 rankings of trainers, type `!ranking`. By default it will rank the top 10 users with the most pokemon. It also has the option of ranking users with the most legendaries, ultra beasts, or shinies by simply entering the choices `l`, `u`, or `s` after the command.

![test](https://github.com/kodycode/PokeBot-Python/blob/master/example_gifs/ranking.gif?raw=true)

## Displaying gifs

To display a gif, simply just type `!gif` followed by the name of the pokemon. If you wanna see the shiny version of the pokemon, simply add an 's' a space after specifying the pokemon name.

![test](https://github.com/kodycode/PokeBot-Python/blob/master/example_gifs/gifs.gif?raw=true)