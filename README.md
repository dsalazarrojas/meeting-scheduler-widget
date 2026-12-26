# Embeddable Scheduling Widget

Free self-hosted booking calendar running on Cloudflare Workers + SQLite Durable Objects.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/dsalazarrojas/meeting-scheduler-widget)

## After deploying

1. In the Cloudflare dashboard, open your new Worker → **Settings** → **Variables and Secrets** and add a secret named `ADMIN_KEY`.
2. Open `https://<your-worker>.workers.dev/admin?cal=discovery` and enter your `ADMIN_KEY` to set your weekly hours and timezone.
3. Paste your Worker URL into [onepageapps.gic.mx/embeddable-scheduling-widget.html](https://onepageapps.gic.mx/embeddable-scheduling-widget.html#embed) (or copy the snippet inside `/admin`) to embed the calendar on any webpage.
