All settings are in the `.env` file. Most of them have a comment in `.env.example`, so here's only what you need to start and what's easy to get wrong.

To copy IDs, enable Developer Mode in Discord settings and right-click a user, server or channel.

## Fill these in

- `TOKEN` - your bot's token
- `CLIENT_ID` - your application's ID
- `OWNER` - your user ID
- `MONGODB_URI` - where the database is. If you use Docker, it's `mongodb://mongo:27017/discordbot`
- `LAVALINK_PASSWORD` - come up with any password
- `DEFAULT_LANG` - `en-US`, `ru-RU` or `uk-UA`
- `DEV_GUILDS_IDS` and `DEV_LOGS_JOINS` - the ones in the example are fake, put your own or leave them empty

For the dashboard settings, see [[Dashboard]].

## Notes

- Keep the quotes in `EMBED_COLOR="#00FF00"`, everything after `#` is a comment without them.
- If you change `DASHBOARD_PORT` and use Docker, change the port in `docker-compose.yaml` too, both in `ports` and in `DASHBOARD_INTERNAL_URL`.
- Leave `DASHBOARD_HOST` empty in Docker, or you won't be able to open the dashboard.
- Don't enable `GAME_SERVERS_ALLOW_PRIVATE` if your bot is on servers you don't trust. People could use it to look around your local network.
- Restart the bot after changing anything. In Docker, run `docker compose up -d`.
