# Second Current

Website mockup for Second Current, a business turning retired drysuits into rucksacks, dry bags, laptop sleeves and kit pouches.

It's a single static page with no build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

- `index.html`: the page (HTML, CSS and a little JS all inline)
- `assets/logo.jpg`: original logo file
- `assets/logo-trim.jpg`: logo with the margins trimmed, used in the hero
- `assets/mark.jpg`: the icon on its own, used in the nav, footer and favicon

Prices, tag codes, suit histories and figures are placeholders. The donation form and "Trace your bag" lookup are front-end only.

## Coming-soon page (removed)

A Netlify holding page used to live in `coming-soon/`. It has been taken offline and removed; it's still in the git history (commit `3fc1a3d`) if it's ever needed again.

`netlify.toml` still points at the removed folder so that any Netlify site still linked to this repo fails to build rather than publishing the mockup. Delete it once the Netlify site has been deleted.
