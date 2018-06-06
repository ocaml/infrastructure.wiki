# Discord OCaml Bot Server

Address: `discord.ocaml.org` or `162.209.96.108`

This machine is used for creating bots to support the Discord chat server. This machine has an `ocaml` user. Currently, the machine is only accessible via `ssh` by Anil and Yotam Barnoy (yotambarnoy (at) gmail.com). Email them for access. 

## Discord-IRC bot
* This bot uses code from https://github.com/reactiflux/discord-irc for the actual bot.
* A configuration file sits at `~/bot/config.json`. This file configures both the IRC details and the discord channel (currently #irc on the ocaml server).
* Running the bot normally requires going to the `~/source/discord-irc` directory and running `npm start -- --config ~/bot/config.json`.
* In order to make sure the bot is run as a daemon, and that resetting the VM will immediately run it, I used the `pm2` package (`sudo npm install -g pm2`).
* Running the bot under pm2 requires the command `pm2 start dist/index.js --name discord_irc -- --config ~/bot/config.json`
* Making sure pm2 can restart the daemon as needed requires `pm2 startup`, copying and pasting the command, and then `pm2 save`. This should not need doing again.

## Discord RSS Bot
* The current RSS bot uses code from https://github.com/bluddy/discord-bot-rss-feed
* The bot sits at ~/source/discord-rss.
* Installing the bot is just a matter of calling `npm install`, and running it is just `npm start`.
* Like the IRC bot, this bot is turned into a persistent daemon with `pm2`. It should be resilient to reboots.