# How to host JaBa on your machine

First you need a bot on Discord:

1. Create an application in the [Developer Portal](https://discord.com/developers/applications).
1. Open the **Bot** page and copy the token. Don't show it to anyone!
1. On the same page enable **Server Members Intent** and **Message Content Intent**. The bot won't start without them.
1. Open the **OAuth2** page and copy the client ID. Copy the client secret too if you want the dashboard.
1. Invite the bot to your server using the URL generator on the same page. Pick the `bot` and `applications.commands` scopes.

Then there are two ways to host JaBa: **manual installation** or using **Docker**. Docker is easier, it comes with the database and Lavalink.

- [[Docker]]
- [[Manual Installation]]

> [!NOTE]
> JaBa uses Discord's [emojis for applications](https://discord.com/developers/docs/resources/emoji#emoji-object-application-owned-emoji). You need to add your own emojis there. The main ones are `success` and `error`, the rest are for `/info`: `pencil`, `bot`, `color`, `calendar`, `calendar2`, `roles`, `crown`, `boost`, `afk`, `users` and `channels`.\
> Emojis are not required for the bot to work!
