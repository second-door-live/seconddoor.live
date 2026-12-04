# seconddoor.live

The public welcome page for Second Door Live: what the platform does and who it's for. Plain HTML and CSS, no build
step, served by GitHub Pages at https://seconddoor.live (see `CNAME`). seconddoorlive.com redirects here with a
Cloudflare redirect rule.

Visits are counted by Cloudflare Web Analytics (the beacon before `</body>`, with seconddoor.live's public site
token): no cookies, so no consent banner, and the footer says so.

The click-through demo with made-up data lives at https://second-door-live.github.io and is made from the
platform's own repository.

To look at it locally:

```bash
python3 -m http.server 8000
```
