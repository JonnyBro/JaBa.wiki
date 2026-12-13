JaBa uses [Lavalink](https://lavalink.dev) to play music. You can skip this page if you don't need music, everything else works without it.

## Installation

If you use [[Docker]], you already have it. If not:

1. Install Java 17 or above.
1. Download `Lavalink.jar` from [here](https://github.com/lavalink-devs/Lavalink/releases) and put it in the `lavalink` folder.
1. Copy `application.example.yml` to `application.yml` in the same folder.
1. Start it from that folder with the password from your `.env`:

   ```sh
   LAVALINK_SERVER_PASSWORD=your-password java -jar Lavalink.jar
   ```

It downloads the plugins by itself.

## YouTube

YouTube wants you to sign in. **Don't use your main account, it can get banned!**

1. Start Lavalink and find a link and a code in its logs.
1. Open the link, enter the code and sign in.
1. Copy the refresh token from the logs to `refreshToken` in `application.yml` and remove the `#` before it. Now you don't have to sign in every time.

## Spotify

Create an app [here](https://developer.spotify.com/dashboard) and copy its client ID and secret to `application.yml`. The music itself is still played from YouTube.

## Yandex Music

Get a token using [this guide](https://github.com/topi314/LavaSrc#yandex-music) and put it in `accessToken`. If your server is outside of Russia/CIS, you may need a proxy, there's an example in the file.

## Notes

- Restart Lavalink after changing `application.yml`. In Docker - `docker compose restart lavalink`.
- If YouTube stopped working, update its plugin in `application.yml`. New versions are [here](https://github.com/lavalink-devs/youtube-source).
- If uploaded files don't play, check `DASHBOARD_INTERNAL_URL` in `.env`. Lavalink downloads them from this address.
- The bot owner can see Lavalink's stats and logs in the dashboard. Stats need `metrics` enabled in `application.yml` (it's enabled in the example) and Lavalink 4.3.0 or above.
- Don't expose the Lavalink port to the internet, the stats are open without a password.
- Lavalink's logs can have your YouTube token in them. Check before sending them to someone.
