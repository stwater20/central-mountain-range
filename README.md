# 中央山脈,你才是挑戰者 🏔️

**繁體中文** · [English](README.en.md)

> 護國神山的颱風戰報——每一句梗,背後都是真實數據,並附上來源。

一個關於「中央山脈擋颱風」的科普小站。按一下,就生成一句護國神山面對颱風的戰報,搭配一條**有出處的真實依據**。用大量的梗把嚴肅的地形氣象學講得好懂又好分享。

🔗 **線上看:** <https://stwater20.github.io/central-mountain-range/>

<br>

## 這裡有什麼

- **護國神山戰報產生器**——按一下,隨機跳出一句梗(如「中央山脈:你才是挑戰者」),下面附上真實依據與來源連結。
- **科學原理牆**——用六個機制解釋中央山脈怎麼破壞、削弱颱風,每一條都附來源。
- **資料來源清單**——所有事實的出處集中列在頁尾,可逐一查證。
- **一鍵分享 / 存成圖片**——分享時連同來源一起帶上;圖片也印上出處。
- **深色 / 淺色主題**、**純前端免安裝**——單一 HTML 檔 + 兩個資料檔。

> ⚠️ 護國神山擋得了風,擋不了雨。同一道山把水氣抬升,迎風面會降下致命豪雨(如 2009 莫拉克八八風災)。本站在玩梗的同時,也認真提醒:面對地形雨,防災與撤離永遠不能鬆懈。

<br>

## 在本機開啟

用瀏覽器直接打開 `index.html` 就好,不需要架伺服器。

<br>

## 一起貢獻(每筆都要附來源)

歡迎補一句戰報或一條原理,但**每一筆事實都必須附上可查證的來源**。內容都在獨立資料檔裡,你不用動 `index.html`:

| 檔案 | 內容 |
| --- | --- |
| `quotes.js` | 戰報(梗 + 事實 + 來源) |
| `reasons.js` | 科學原理(說明 + 來源) |

格式:
```js
{ line: "梗(大字)", fact: "真實依據", src: { name: "來源名", url: "https://..." } },
```

流程:**Fork → 編輯 `quotes.js` → 送出 Pull Request**。詳見 [CONTRIBUTING.md](CONTRIBUTING.md)。

<br>

## 資料來源 / Sources

- [ETtoday:鄭明典證實「護國神山」是真的](https://www.ettoday.net/news/20211125/2131472.htm)
- [維基百科:中央山脈](https://zh.wikipedia.org/wiki/中央山脈)
- [文化大學 ASRAD:沿臺灣中央山脈前進颱風之地形影響研究](https://asrad.pccu.edu.tw/dbar/doc_journal/沿臺灣中央山脈前進颱風之地形影響研究/)
- [天下雜誌:「護國神山」真能抵擋颱風嗎?](https://www.cw.com.tw/article/5114462)
- [NCDR 全球災害事件簿:莫拉克颱風資訊](https://den.ncdr.nat.gov.tw/1132/1188/1204/2447/2505/)
- [臺灣大學:莫拉克颱風綜觀環境與降雨特徵分析](http://mopl.as.ntu.edu.tw/web/ASJ/38/38-1-2.pdf)

<br>

## 部署到 GitHub Pages

**Settings → Pages** → Source「Deploy from a branch」→ 分支 `main`、資料夾 `/ (root)` → 存檔。

<br>

## 免責聲明

站上的梗是科普的包裝,但每一筆事實都力求正確並附來源。颱風災害的敘述(尤其莫拉克八八風災)以尊重與紀念的態度呈現,無意輕慢。氣象資訊請以中央氣象署最新發布為準。

<br>

## 更多工具

想算颱風假?→ <https://typhoon.sectools.tw> ・ 更多工具 → <https://sectools.tw/tools>

---

<sub>Made with facts (and a few memes) for every Taiwanese typhoon season. 🏔️</sub>
