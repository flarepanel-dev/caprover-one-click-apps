# FlarePanel for CapRover

A CapRover one-click app repository for [FlarePanel](https://flarepanel.dev), open-source (AGPL) web and product analytics: realtime visitors, funnels, retention, session replay, revenue, AI crawler tracking and an AI chat with your own key. No cookies by default.

## Install

1. In CapRover, open **Apps → One-Click Apps/Databases**.
2. At the bottom, under **3rd party repositories**, add:

   ```
   https://flarepanel-dev.github.io/caprover-one-click-apps
   ```

3. Search for **FlarePanel**, enter an app name and deploy.

The app runs the API and background jobs in one container, the dashboard, ClickHouse, Redis and Redpanda, with a small Caddy proxy that serves the dashboard and the API under `/api` on one domain. The server needs about 4 GB of memory.

After the first start (1 to 2 minutes), open `http://<app-name>.<your-root-domain>` and create the first account. If you enable HTTPS or connect a custom domain, update `API_URL` and `DASHBOARD_URL` on the `-api` and `-dashboard` apps and restart both.

## Links

- Documentation: https://docs.flarepanel.dev/self-hosting/server
- Source: https://github.com/flarepanel-dev/flarepanel

The files in `v2` to `v5` are built with the [CapRover one-click apps](https://github.com/caprover/one-click-apps) tooling.
