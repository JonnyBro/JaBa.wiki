## Requirements

To host JaBa yourself, you'll need:

- Some free time
- A machine that runs Linux. On Windows use WSL or [[Docker]], the start scripts don't work in the regular console
- [Node.js v22.23.0 or above](https://nodejs.org/) (You can use [NVM](https://github.com/nvm-sh/nvm) to manage your Node installations)
- [Git](https://git-scm.com)
- [pnpm](https://pnpm.io/)
- [MongoDB v8 or above](https://www.mongodb.com/)
- [[Lavalink]] if you want music

## Configuration

1. Clone the repo - `git clone https://github.com/JonnyBro/JaBa.git`.
1. Copy the sample configuration file `.env.example` to `.env`.
1. Open `.env` and [[configure your bot|Configuration]].

## Production

1. Install dependencies - `pnpm install`.
1. Build your bot - `pnpm build`.
1. Start your bot - `pnpm start`.

## Development

1. Install dependencies - `pnpm install`.
1. Set `DASHBOARD_URL` to `http://localhost:5173`.
1. Start the bot and the dashboard in development mode - `pnpm dev`.

## Notes

- You can use PM2 to manage your bot's process and run it automatically if the machine is restarted.
  - [Install PM2](https://pm2.keymetrics.io/)
  - To run JaBa with PM2, run: `pnpm run pm2`
  - To start it with the machine, run `pm2 startup` and then `pm2 save`
- If Discord shows old commands, run `pnpm delete-commands` and restart the bot.
