# Central Mountain Range: Come At Me, Typhoons 🏔️

[繁體中文](README.md) · **English**

> Taiwan's "guardian mountain" vs. the typhoons — every punchline backed by a real fact, with a source.

A science-comms site about how Taiwan's Central Mountain Range blocks and weakens typhoons. Click a button for a battle-report meme, each paired with a **sourced factual note**. Serious terrain meteorology, made shareable with a lot of jokes.

🔗 **Live site:** <https://stwater20.github.io/central-mountain-range/>

<br>

## What's inside

- **Guardian-range generator** — one click gives a meme (e.g. "You're the challenger here."), with a real fact and a source link beneath it.
- **How it works** — six mechanisms explaining how the range tears apart and weakens typhoons, each cited.
- **Sources list** — every fact's source is collected at the bottom for verification.
- **Share / Save as image** — sharing carries the source; the image is stamped with it too.
- **Light / dark theme**, **no build step** — one HTML file plus two data files.

> ⚠️ The range blocks wind, not rain. The same terrain lifts moisture into catastrophic rainfall on windward slopes (e.g. Typhoon Morakot, 2009). This site jokes about the wind, but takes the rain — and disaster preparedness — seriously.

<br>

## Run it locally

Open `index.html` in your browser. No server required.

<br>

## Contributing (every fact needs a source)

Add a battle report or a mechanism — but **every fact must cite a verifiable source**. The content lives in standalone data files, so you never touch `index.html`:

| File | Contents |
| --- | --- |
| `quotes.js` | Reports (meme + fact + source) |
| `reasons.js` | Mechanisms (explanation + source) |

Format:
```js
{ line: "meme (big text)", fact: "the real fact", src: { name: "Source name", url: "https://..." } },
```

Flow: **fork → edit `quotes.js` → open a pull request**. See [CONTRIBUTING.en.md](CONTRIBUTING.en.md).

<br>

## Sources

- [ETtoday: former CWB director confirms the "guardian mountain" effect](https://www.ettoday.net/news/20211125/2131472.htm)
- [Wikipedia: Central Mountain Range](https://zh.wikipedia.org/wiki/中央山脈)
- [PCCU ASRAD: terrain effects on typhoons crossing the Central Mountain Range](https://asrad.pccu.edu.tw/dbar/doc_journal/沿臺灣中央山脈前進颱風之地形影響研究/)
- [CommonWealth Magazine: can the "guardian mountain" really block typhoons?](https://www.cw.com.tw/article/5114462)
- [NCDR disaster archive: Typhoon Morakot (2009)](https://den.ncdr.nat.gov.tw/1132/1188/1204/2447/2505/)
- [NTU: synoptic environment and rainfall analysis of Typhoon Morakot](http://mopl.as.ntu.edu.tw/web/ASJ/38/38-1-2.pdf)

<br>

## Deploy to GitHub Pages

**Settings → Pages** → Source "Deploy from a branch" → branch `main`, folder `/ (root)` → save.

<br>

## Disclaimer

The memes are packaging; every fact is checked and sourced. Typhoon-disaster references (especially Morakot's 2009 flood) are presented with respect. For live weather, always follow Taiwan's Central Weather Administration.

<br>

## More tools

Typhoon-day odds? → <https://typhoon.sectools.tw> · More tools → <https://sectools.tw/tools>

---

<sub>Made with facts (and a few memes) for every Taiwanese typhoon season. 🏔️</sub>
