# Contributing reports (every fact needs a source) 🏔️

[繁體中文](CONTRIBUTING.md) · **English**

Add a guardian-range battle report or a mechanism. **The core rule of this site: every fact must come with a verifiable source.** Entries without a source won't be merged.

**Every contribution goes through a pull request** — nobody pushes to `main` directly.

The content lives in standalone data files, so **you never touch `index.html`**:

| File | Contents |
| --- | --- |
| `quotes.js` | Reports (meme + fact + source) |
| `reasons.js` | Mechanisms (explanation + source) |

<br>

## How to add a report

1. Click **Fork** in the top-right.
2. Open **`quotes.js`** and append an entry to `window.QUOTES`:
   ```js
   { line: "You come in, but you don't leave the same.", fact: "A typhoon's low-level structure is often torn apart by the range…", src: { name: "Source", url: "https://..." } },
   ```
   - `line`: the meme (shown as big text).
   - `fact`: the matching real fact.
   - `src`: **both a source name and URL are required.** Prefer the weather agency, academic institutions, or reputable media.
3. Commit → open a **pull request** describing what you added.

To add a mechanism, edit **`reasons.js`**:
```js
{ title: "Title", zh: "Explanation (Chinese)", src: { name: "Source", url: "https://..." } },
```

<br>

## A few ground rules

- **Every entry needs a source**, and it must actually support the fact you wrote.
- When referencing typhoon disasters (e.g. Morakot's 2009 flood), write with respect — never joke about casualties.
- One to a few entries per PR, so it's easy to review.
- Open `index.html` locally to check it renders.

<br>

## Code changes

Interface, animation (rain/mountains), sharing, and theme changes are welcome too — open a PR with a short description.

Thanks for making the science clearer and more trustworthy. The data does the talking; the memes are just packaging. 🏔️
