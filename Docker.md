## Requirements

- [Docker](https://docs.docker.com/engine/install) and **Docker Compose** (included with Docker) installed
- [Git](https://git-scm.com)
- AMD64 or ARM64 processor

## Configuration

1. Clone the repo - `git clone https://github.com/JonnyBro/JaBa.git`.
1. Copy the sample configuration file `.env.example` to `.env`.
1. Open `.env` and [[configure your bot|Configuration]]. Set `MONGODB_URI` to `mongodb://mongo:27017/discordbot`, `localhost` won't work here.
1. Copy `lavalink/application.example.yml` to `lavalink/application.yml` and [[set up the music|Lavalink]]. You need this file even if you don't change anything in it.
1. On Linux, let Lavalink save its plugins:

   ```sh
   mkdir -p lavalink/plugins
   sudo chown 322:322 lavalink/plugins
   ```

## Build and Run

If using pre-built images:

```sh
docker compose up -d
```

If building your own image, uncomment `build: .` in `docker-compose.yaml` first:

```sh
docker compose up -d --build
```

- The `jaba` service runs the bot and the dashboard.
- The `lavalink` service plays the music.
- The `mongo` service provides a MongoDB instance for the bot.

Something's wrong? Check the logs - `docker compose logs -f`.

## Notes

- Only the dashboard port (6548) is exposed by default. If you need to access MongoDB or Lavalink from your host, uncomment the `ports` section in their services.
- MongoDB has no password, so don't expose it to the internet.
- The database is stored in the `jaba_mongo_data` volume and uploaded music in `jaba_uploads`. `docker compose down -v` deletes both, be careful!
