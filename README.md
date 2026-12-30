# ASX ETF Screener

Live site: **https://megacolab.github.io/ETF-Screener/**

A static screener for ASX-listed ETFs/ETPs with AUM of A$100M or more. Filter by search (ticker or name), minimum AUM, maximum MER, minimum yield, category and product type. Each ticker opens in the owner's charts app; the small TV link opens its TradingView symbol page.

Data source: the ASX Investment Products monthly Excel report (sheet "Spotlight ETP List"). Fields: ticker, type, name, ASX category, AUM (A$m), MER, 1Y total return, distribution yield.

## Files

- `index.html`: the whole app (HTML, CSS, JS, no dependencies).
- `data.csv`: the data. Line 1 is a comment with the as-of date and source.
- `docs/gemini-monthly-update-prompt.md`: prompt for a monthly automated refresh.
- Branch `picks`, file `chosen.json`: your two lists (Core and Trading). It lives on its own branch so saving a pick never triggers a site rebuild, and a monthly data update never touches it.

## The Core and Trading lists

- Every ETF row has a ★ (Core: stable, long-term picks) and a ⚡ (Trading: higher-volatility themes). One ETF can be in both lists.
- The **★ Core** and **⚡ Trading** tabs show each list with a note and the date added. On the Trading tab you can also give each pick a **Theme** (for example semis, cyber, memory) and filter the list by theme.
- **Copy list** copies the open tab as semicolon-separated text with a header row (on Trading, filtered by theme if one is selected). **Copy link** opens the same tab, and theme, for anyone you send it to.
- The lists are stored in this repo (branch `picks`), so they are the same on every device. They are public: anyone with the site link can view them.
- The lists ignore the filters. If a pick later drops out of the data set (under A$100M or delisted), it stays with its last-known numbers and a "No longer in the data set" tag.
- Older `#tab=chosen` links open the Core tab.

## Editing the lists

Everyone can view the list; only you can change it, using a GitHub token saved in that browser. Set up once per device:

1. Go to https://github.com/settings/personal-access-tokens/new (Settings, Developer settings, Personal access tokens, Fine-grained tokens, Generate new token).
2. Token name: `ETF screener picks`. Expiration: your choice (you will need a new token when it expires).
3. Resource owner: **MegaColab**. Repository access: **Only select repositories**, then choose **ETF-Screener**.
4. Repository permissions: **Contents: Read and write** (Metadata read-only is added automatically). Generate the token and copy it (it starts with `github_pat_`).
5. Open the site, click **Unlock editing**, paste the token, click **Unlock**.

Notes: the token is stored only in that browser's local storage and is sent only to api.github.com. It can change this repo's files, so treat it like a password, use it only on your own devices, and revoke it any time from the same GitHub settings page. Click **Editing on** to lock a device again.

## Open it

Go to https://megacolab.github.io/ETF-Screener/ . Opening `index.html` by double-clicking will not load the data (browsers block local file reads); use the site, or run `python3 -m http.server` in this folder and open http://localhost:8000.

## Update the data (monthly)

Any one of these:

1. Ask Claude: "update". It pulls the latest ASX report and commits the new `data.csv`.
2. Use the Gemini prompt in `docs/`.
3. Yourself, from the site: download the latest Excel from the [ASX monthly reports page](https://www.asx.com.au/issuers/investment-products/asx-investment-products-monthly-report), open the site, click **Unlock editing** (see below), expand "Update the data", choose the .xlsx, then click **Save to site**. The page checks that the file is newer than the saved data, then commits `data.csv`; the live site updates in about a minute (refresh after that). Until you click Save to site, the import is only shown in your browser tab and a refresh goes back to the saved data. "Copy data.csv" is just a manual backup.

The ASX posts each report around the 10th-15th of the following month.

For information only, not financial advice.
