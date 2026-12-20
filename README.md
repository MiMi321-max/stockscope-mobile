# StockScope mobile

A phone app (installed from Chrome) that shows StockScope's scores for your watchlist.
GitHub checks the market twice every weekday morning and sends one notification to the ntfy app.
Nothing runs on your computer. Your trades are saved on your phone only.

## One-time setup (all on your phone, in Chrome, at github.com)

1. **New repository:** open https://github.com/new
   - Repository name: `stockscope-mobile`
   - Choose **Public** (free GitHub Pages needs it; anyone who finds it can see your watchlist and the scores, but not your trades)
   - Tick **Add a README file** → tap **Create repository**
2. **Upload the app:** in the new repository tap **Add file → Upload files**, choose `stockscope-mobile.zip` and
   `watchlist.txt`, then tap **Commit changes**.
3. **Add the schedule:** tap **Add file → Create new file**. Type the name `.github/workflows/check.yml`
   (with the dot at the start). Open the file `check.yml`, copy all of its text, paste it into the big box,
   then tap **Commit changes** twice.
4. **Turn on the web page:** **Settings** (top menu, ⚙) → **Pages** (left list) → under **Build and deployment**,
   change **Source** to **GitHub Actions**.
5. **Notifications:** **Settings → Secrets and variables → Actions → New repository secret**.
   Name: `NTFY_TOPIC`. Secret: your topic name. Tap **Add secret**. In the ntfy app tap **+**, type the same topic, tap **Subscribe**.
6. **First check:** **Actions** tab → **StockScope check** → **Run workflow** → **Run workflow**. Wait for the green tick (3–5 minutes).
7. **Open the app:** `https://YOUR-GITHUB-NAME.github.io/stockscope-mobile/` → Chrome menu ⋮ → **Add to Home screen** → **Install**.

## What's in the app

- **Watch:** US / EU switch, a search box, the price-per-share slider and six tabs: Next 48 h, 1-Month Swing (flips),
  Medium, Long-term (with sort chips), Explosive (unusual interest with a breakout vs pump-and-dump check, including
  today's biggest movers) and Overview (the original composite score). Stocks you observe are listed first.
- **Stock details:** chance of being higher in about 1, 3 and 6 months, every score with the reasons behind it,
  a 90-day chart, the interest and risk check, percentage chances and news.
- **Search:** type any US or European ticker or company name in the search box and tap Analyse. GitHub analyses
  it and the result opens about 2 minutes later. One-time setup: More → Search and refresh (a GitHub key).
- **Refresh:** tap ↻ (top right) for brand-new market data. GitHub runs a quiet check (no notification) and the
  app updates itself about 2 minutes later. Uses the same key as search.
- **Alerts:** everything the checks flagged on your observed stocks.
- **My trades:** your XTB trades, open positions, floating and realized profit or loss.

## Everyday use

- Mondays to Fridays at about 07:30 and 13:30 Warsaw time in winter (08:30 and 14:30 in summer) you get a notification:
  before Europe opens, and in the US pre-market. Tap it to open the app.
- Change which stocks are checked: in the app, **More → Edit watchlist on GitHub**. Put `!` before a ticker to get alerts for it.
- Record your XTB trades under **My trades**. Save a backup file under **More** now and then.
- Optional better news: add a second secret `FINNHUB_API_KEY` with a free key from https://finnhub.io/register

Educational signals only. Not financial advice.
