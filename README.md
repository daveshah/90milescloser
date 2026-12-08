# 90milescloser.org

Landing page for 90 Miles Closer (90MC). Static HTML/CSS with no build step and no dependencies.

```
index.html               the page
css/site.css             all styles; design tokens are at the top (:root)
assets/hero-straits.svg  placeholder hero art (linocut style); swap it when the final art lands
assets/favicon.svg
```

## Preview

```sh
python3 -m http.server 8790   # then open http://localhost:8790
```

## Link preview image

`assets/og-image.jpg` (1200×630) is the image that Messages, Slack, and social apps show when someone shares the link.
Its source is `tools/og-card.html`. After changing the headline or art, regenerate it:

```sh
python3 -m http.server 8790 &
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars \
  --window-size=1200,630 --virtual-time-budget=5000 \
  --screenshot=/tmp/og.png http://localhost:8790/tools/og-card.html
sips -s format jpeg -s formatOptions 88 /tmp/og.png --out assets/og-image.jpg
kill %1
```

## Design direction

Linocut / woodcut print: black ink on warm paper, with hibiscus pink and marigold as spot colors, used sparingly.
Display type is Oswald (condensed, uppercase). Body type is Source Serif 4. Both load from Google Fonts.

## Before launch

- [ ] Confirm `hello@90milescloser.org` exists, or swap in the real address.
- [ ] Swap in the final hero art. To keep the layout as is, use a portrait image of about 600×640.
- [ ] Pick a host and point DNS. Any static host works: Cloudflare Pages, Netlify, or GitHub Pages (add a `CNAME` file there).
- [ ] Optional: self-host the fonts so the page makes no third-party requests.
