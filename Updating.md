> [!WARNING]
> Make a backup first! The bot can change the database after an update, and the old version may not work with it.

## Docker

1. Make a backup - `docker exec mongo mongodump --archive --gzip > backup.gz`.
1. Download the new version - `git pull` and `docker compose pull`.
1. Start it - `docker compose up -d`.

If you build your own image, skip `docker compose pull` and run `docker compose up -d --build`.

To restore the backup (this replaces your current data):

```sh
docker exec -i mongo mongorestore --archive --gzip --drop < backup.gz
```

## Manual installation

1. Make a backup with [mongodump](https://www.mongodb.com/docs/database-tools/mongodump/).
1. Download the new version - `git pull`.
1. Install dependencies and build - `pnpm install` and `pnpm build`.
1. Restart the bot. With PM2 - `pm2 restart jaba`.

## Notes

- New settings can appear in `.env.example` and `lavalink/application.example.yml`. Compare them with your files after updating.
- What's new is on the [releases page](https://github.com/JonnyBro/JaBa/releases).
