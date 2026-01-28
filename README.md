# Parents' Online Safety Corner: static HTML page

Notes while building a static HTML page for parents of teenagers.

## Why this page

Teens get friend requests from people with attractive photos. Show them how to check where a photo comes from.

## What I did

One `index.html` and a stylesheet. The widget snippets are pasted as-is. `tools/set-ref.mjs` swaps your referral code into every file in one go.

## Embed code used

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Run it

- [ ] Open `index.html` in a browser, or serve the folder with `python -m http.server`.
- [ ] Set your code: `node tools/set-ref.mjs YOURREFCODE`.

```bash
python -m http.server 8080
```

## Things I ran into

- The widget scripts load from faceseek.online, so the page needs internet access.
- A strict Content-Security-Policy has to allow `script-src https://www.faceseek.online`.

## Next

- Dark theme
- Cookie-free analytics snippet
- A second page with usage tips

## Related

Demo: https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/ (Hugging Face Space, runs in the browser).

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

MIT
