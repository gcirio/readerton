# Readerton

RSS feed reader that fetches articles, strips them to clean readable HTML, and publishes a static site to pCloud.
The main purpose is to be able to use a (very) old E Ink reader to read blog and newsletter content. Old readers have old web browsers that can't handle the modern web (html, css, javascript, SSL, etc). Therefore, the web content needs to be converted into plain simple HTML and served from a static, non-SSL website.

## What it does

1. Reads RSS feeds defined in `config.json`
2. Fetches each article, extracts the main content, and saves it as a self-contained HTML file (images are inlined as data URIs)
3. Generates an `index.html` listing all articles
4. Uploads everything to `/Public Folder/readerton` on pCloud

Sets up job to run daily via a Modal scheduled function. A small FastAPI web UI is also deployed for browsing articles and flagging them for removal.

## Project structure

```
config.json       # feed names and URLs
main.py           # core logic (feed processing, HTML generation)
modal_app.py      # Modal app: scheduled job + web UI
```

## Configuration

Edit `config.json` to add or remove feeds:

```json
{
  "base_html_folder_name": "articles",
  "feeds": {
    "feed_name": "https://example.com/feed"
  }
}
```

## Local usage

```sh
uv run main.py
```

Articles are written to the `articles/` folder.

## Modal deployment

### Authorize Readerton with pCloud

Sign in to [pCloud My Apps](https://docs.pcloud.com/my_apps/) with your Europe-region account and request a new app named `Readerton` for **Personal use**. Select **All folders** and enable **Write access**, because Readerton publishes to your existing `/Public Folder/readerton`, not to an isolated app folder. This grants access to more than the Readerton folder. pCloud must approve the request before the app's client ID and client secret are available.

After approval, run this one-time command from the repo in a private terminal. Open the link it prints, complete any verification and approve Readerton in your browser, then enter the authorization code pCloud displays. This uses pCloud's [authorization code flow](https://docs.pcloud.com/methods/oauth_2.0/authorize.html) without a redirect URI, so you don't need a callback server.

```sh
uv run python -c '
from getpass import getpass
from urllib.parse import urlencode

import requests

client_id = input("pCloud client ID: ").strip()
query = urlencode({"client_id": client_id, "response_type": "code"})
print(f"Open in your browser: https://my.pcloud.com/oauth2/authorize?{query}")
code = getpass("Authorization code shown by pCloud: ").strip()
client_secret = getpass("pCloud client secret: ").strip()

response = requests.post(
    "https://eapi.pcloud.com/oauth2_token",
    data={"client_id": client_id, "client_secret": client_secret, "code": code},
    timeout=30,
    allow_redirects=False,
)
response.raise_for_status()
if response.is_redirect:
    raise SystemExit("Unexpected redirect from the pCloud token endpoint.")
data = response.json()
result = data.get("result")
if result != 0 or not data.get("access_token"):
    raise SystemExit(f"pCloud token exchange failed (result={result}).")
print("Set PCLOUD_ACCESS_TOKEN in Modal to this value:")
print(data["access_token"])
'
```

In the Modal environment where you deploy, set `PCLOUD_ACCESS_TOKEN` in the `pcloud-credentials` secret to the printed token. Keep the token private.

### Deploy

```sh
# Deploy (or redeploy after changes)
uv run modal deploy modal_app.py

# Trigger a run manually
uv run modal run modal_app.py::update
```

## Requirements

- Python 3.11+
- A [Modal](https://modal.com) account
- A [pCloud](https://www.pcloud.com) account (Europe data center)
