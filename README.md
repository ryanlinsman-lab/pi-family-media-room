# Pi Family Media Room

A static Raspberry Pi family media portal starter. Open index.html in a browser to select and play compatible local videos and audio, or display photos. There are no dependencies, accounts, public media, external requests from the application, or server-side storage. Playback depends on the browser's codec support. The queue is temporary.

## GitHub Pages

Publish the main branch from / (root) in Settings → Pages → Deploy from a branch. The public site is a demo, not a private media server. Never commit personal media, credentials, or private network details.

## Raspberry Pi

Open index.html directly in the Pi's browser for local use. For access from other devices, serve this folder behind a LAN-only web server and use its local address. This starter does not browse a Pi media library or provide authentication; do not expose a private media directory to the internet.
