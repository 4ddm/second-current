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

## Coming-soon page (Netlify)

`coming-soon/` is a self-contained holding page with an email signup. `netlify.toml` tells Netlify to publish that folder, so a Netlify site linked to this repo serves the holding page, while GitHub Pages keeps serving the full mockup.

The signup uses [Netlify Forms](https://docs.netlify.com/forms/setup/). Netlify picks up the `launch-list` form on deploy. Sign-ups appear under **Forms** in the Netlify dashboard, where you can also turn on email notifications. The form only works on the Netlify deploy, not when you open the file locally.

When the real site is ready, change `publish` in `netlify.toml` to point at it.
