# Orelvar Radar

## Set up (once)
1. Unzip. On github.com create a **public** repository, for example `orelvar-radar`.
2. Upload everything inside this folder (Add file, Upload files). Check that `.github/workflows/daily.yml` arrived. If not, use Add file, Create new file, type that path and paste its contents.
3. Settings, Secrets and variables, Actions, New repository secret: name `GEMINI_API_KEY`, value your key.
4. Settings, Pages, Source: **GitHub Actions**.
5. Actions, Daily radar, Run workflow.
6. Open `https://YOUR-USERNAME.github.io/orelvar-radar/`.

## Install as an app
Computer (Chrome or Edge): click the install icon in the address bar. Android: menu, Add to Home screen. iPhone: Share, Add to Home Screen.

## Daily use
It runs about 06:17 Nigerian time (GitHub can be late). Open the app to read. To fetch again during the day, run the workflow from the Actions tab.

## Changing sources
Edit `feeds.json`. A source that fails shows in the Sources tab. Google News is off; set `use_google_news` to true to turn it on (its feeds are meant for personal use, and your page is public).

Nigerian regulators (NDPC, NITDA, CBN, NCC) are not fetched directly. Check their sites yourself.
