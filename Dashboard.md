The dashboard is a website where you can change server settings, control the music, make playlists and so on. You don't have to use it, leave `DASHBOARD_URL` empty to disable it.

## Configuration

1. Open your application in the [Developer Portal](https://discord.com/developers/applications) and go to the **OAuth2** page.
1. Copy the client secret to `CLIENT_SECRET` in `.env`.
1. Add a redirect - `http://localhost:6548/auth/callback`.
1. Run `openssl rand -hex 32` and put the result in `DASHBOARD_SECRET`.
1. Restart the bot and open `http://localhost:6548`.

## Using your own domain

1. Set `DASHBOARD_URL` to your address, for example `https://jaba.example.com`.
1. Set `DASHBOARD_BEHIND_PROXY` to `true`.
1. Add `https://jaba.example.com/auth/callback` to the redirects in the Developer Portal.
1. Set up your reverse proxy. Here's an example for nginx:

   ```nginx
   location / {
       proxy_pass http://127.0.0.1:6548;
       proxy_http_version 1.1;
       proxy_set_header Host $host;
       proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
       proxy_set_header X-Forwarded-Proto $scheme;
       proxy_set_header Upgrade $http_upgrade;
       proxy_set_header Connection "upgrade";
       client_max_body_size 100m;
   }
   ```

1. Close the port from everyone else. In `docker-compose.yaml` change `"6548:6548"` to `"127.0.0.1:6548:6548"`. Without Docker set `DASHBOARD_HOST` to `127.0.0.1`.

## Notes

- "Invalid OAuth2 redirect_uri" means that the redirect in the Developer Portal is different from your `DASHBOARD_URL`.
- If you can't sign in on your domain, check `DASHBOARD_BEHIND_PROXY` and the `X-Forwarded-Proto` line in the proxy config.
- If you see "Not found" instead of the dashboard, you forgot to run `pnpm build`.
- The owner page is only visible to the user from `OWNER`.
