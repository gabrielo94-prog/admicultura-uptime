# admicultura-uptime

GitHub Actions checks [https://www.admicultura.com](https://www.admicultura.com) every 5 minutes and sends a phone alert through [ntfy.sh](https://ntfy.sh) when the site goes down or comes back up.

The site is behind a Cloudflare Tunnel. An HTTP 200 that is actually a Cloudflare error page (`error 1033`, tunnel unreachable, and similar) counts as down. A failure is checked a second time after 30 seconds. Alerts fire only when the state changes, not on every run while the site stays down.

## Secret

Create a repository secret named `NTFY_TOPIC` (Settings → Secrets and variables → Actions) set to your ntfy topic name. The workflow reads that secret and does not store the topic in the repo. The job fails if the secret is missing or empty.

## Test notification

1. Open the **Actions** tab.
2. Choose **Uptime**.
3. Click **Run workflow**, check **test**, and run it.

That sends a notification titled "Test from GitHub Actions" and does not change the saved up/down state.

