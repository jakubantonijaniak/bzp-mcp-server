# Assets

## demo.gif

`demo.gif` is currently a **placeholder** and is deliberately **not embedded in the README** —
an unfinished visual at the top of a portfolio piece reads worse than none, so the mermaid
architecture diagram leads instead.

When your screencast is ready, drop it here under the same filename and add the hero embed
back as a one-line follow-up commit — directly under the tagline in `README.md`:

```markdown
![Demo](docs/assets/demo.gif)
```

A single sharp screenshot works too, if a GIF is more effort than it's worth right now.

### What to record

The natural-language flow, answered inside the client:

1. Type the question in Polish: *"pokaż mi przetargi dla firmy budowlanej w Warszawie"*
2. Let the tool calls be visible — resolving the industry to a CPV code, then the search
3. End on the answer: a few tender titles with their deep links

Keep it under ~20 seconds. A reviewer decides in the first few.

### Recording tips

- Record at 1200×630 or another 16:9-ish ratio so it matches the placeholder framing
- Zoom the client's text up a little — GIFs get downscaled in the README column
- Trim dead air at the start; open on the question already being typed
- Keep the file under ~5 MB or GitHub will be slow to load it; reduce the frame rate to
  10–12 fps and drop the colour depth before you shorten the content

### Suggested tools

- **macOS** — [Kap](https://getkap.co) or QuickTime + [Gifski](https://gif.ski)
- **Cross-platform** — [Peek](https://github.com/phw/peek) (Linux), [ScreenToGif](https://www.screentogif.com) (Windows)

### Before you commit

Check that no private information is in frame — local file paths, tokens, other browser tabs,
notifications, or internal hostnames.
