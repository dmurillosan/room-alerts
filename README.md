# Room Alerts

A self-hosted options-trading app: a redesigned 3D front end I trade from, built on a chart engine that draws volume, trendlines, ATR zones and moving averages for every alert, and a results dashboard that keeps score.

![Room Alerts Beta home screen: the title and the Trade, Positions, History and Replay buttons drawn in a 3D videotape scene](screenshots/00a-beta-home.png)
*The home screen. The title and the four buttons (Trade, Positions, History, Replay) are part of the 3D scene; the page needs WebGL 2.*

## Overview

I built Room Alerts to answer one question honestly: do the chart setups I trade on have an edge once real option prices are applied? The app watches a fixed watchlist of large-cap stocks and ETFs (SPY, QQQ, TSLA, META, NVDA, AAPL, AMZN and others). It checks about 40 named strategies on hourly, daily and weekly candles. When one fires, it raises an alert on the exact candle that triggered it and recommends an option contract.

The project has three layers, and this page follows them from the top down:

| Layer | Port | What it is |
|---|---|---|
| [Front end: Room Alerts Beta](#front-end-room-alerts-beta) | 8007 | The redesigned page I trade from: three timeframes, the day's alerts, positions and history. |
| [Chart engine: Room Alerts Beta (original)](#chart-engine-room-alerts-beta) | 8001 | The original beta and the backend for 8007. It computes and draws everything a setup is judged on: volume, trendlines, ATR zones and moving averages. |
| [Results: the original dashboard](#results-the-original-dashboard) | 8000 | The first Room Alerts app. It runs the scanner, paper-trades every alert and keeps score per strategy. |

I am the only user.

This repository holds the documentation and pictures. The source code is not included.

## Demo: one trading day in three minutes

[![Show reel: the Positions page with one contract turned gold at +200%. Select the picture to open the video.](screenshots/00j-show-reel-poster.png)](media/room-alerts-show-reel.mp4)

*Select the picture to open the video (3 min 21 s, 1080p, with sound). If the page does not play it, use the download button there.*

The show reel is a page of the app itself. It plays one made-up trading day at high speed and goes through every page, so it shows what a normal day with Room Alerts feels like: wait for the candle to close, hear an alert, buy it in two steps, then watch the contracts and let the sell rules do their work. Every sound is the app's own sound, so turn the volume up.

Nothing in the video is real. The day, the four alerts, the prices and the $3,000 account are made up for the show, and the line "a made-up day, nothing is real" stays on the screen from start to finish. No order leaves the page.

| Time | What happens |
|---|---|
| 0:06 | 9:30, the market opens: three beeps and the bell. Ten minutes before each hourly candle closes, a tick-tock tells me to look at what is forming. |
| 0:23 | The first alert arrives. I open it, pick a contract by price, review the order and buy it. |
| 0:32 | Two more alerts, then a fourth one that gets a stop loss. Four contracts are open. |
| 0:59 | Positions: each contract is a tower. It is teal above the price I paid and orange below it. |
| 1:02 | The first sale with a profit: one contract doubles and its sell limit fills. |
| 1:14 | A contract passes +100% and glows. With "unlimited growth" on, it has no profit target, only a floor that follows the price up. |
| 1:20 | The stop loss sells the losing contract at -50%. |
| 1:31 | +200%: the whole contract turns gold. |
| 1:40 | Hold E on Positions: the stock's hourly, daily and weekly charts appear beside the contract. |
| 1:54 | +300%, the jackpot. |
| 2:07 | Back on the Trade page: hold R for the sector's hourly chart, hold Q for the week's balance of calls against puts. |
| 2:47 | History: every trade of the day, with the success rate and the profit per day. |
| 2:53 | Replay: any past day again, candle by candle. |
| 3:03 | 4:00, the closing bell, and the total for the day. |

The video was recorded frame by frame from the running page, so the motion is exact. Two labels that name outside sources were replaced with neutral words for the recording.

## Front end: Room Alerts Beta

Room Alerts Beta is the newest version of the alert room, redesigned as a 3D scene with an old-videotape look. It is a single page reached privately over Tailscale. The title, buttons and panels are drawn in WebGL and the charts sit on top of them. Moving between pages flies the camera through the pressed button. A recording counter at the bottom counts down to the market close.

*Pictured at the top of this page.*

### Trade: three timeframes and the day's alerts

![Trade page: SPY hourly, daily and weekly charts side by side above the list of today's alerts](screenshots/00b-beta-trading.png)
*The Trade page: hourly, daily and weekly charts of one symbol side by side, with moving averages, the 2x ATR band, automatic trendlines and an arrow for every alert. Today's alerts are listed below.*

The Trade page puts the three candle sizes the scanner uses next to each other, so a signal can be read against the bigger trend in one glance. The header has the toggles (trendlines, ATR 2x, sounds, music), the SMA 20/40/100/200 key, the live price and the symbol picker. Below the charts, the alert list filters by today or history, calls or puts, and candle size. Its source chips (Priority, Bullish, and the strategy groups by where they came from) show or hide whole groups of strategies, and Focus limits the list and the sounds to a short set of stocks.

![An alert opened: the hourly chart is highlighted with "Alert fired here" and the trigger candle is boxed on all three charts](screenshots/00c-beta-alert-open.png)
*Clicking an alert (here an SPY hourly downtrend-channel breakout) highlights the chart it fired on, boxes the trigger candle on every timeframe and shows the full alert line: strategy, time, whether it was confirmed and the close.*

### Positions

![Positions page with one column per open contract and a detail panel for NVDA](screenshots/00d-beta-positions.png)
*Positions, shown with the app's built-in example of 10 made-up trades. Each open contract is a column whose height is its value against the price paid, with the best price, stop and target marked. The panel on the right shows the selected contract and its exit rules.*

### History

![History page: success rate, weekly profit, net by trading day and contract history](screenshots/00e-beta-history.png)
*History, filled with made-up trades for this picture: success rate, profit by week, net result by the day a contract was bought, and every finished contract with what it cost and what it sold for.*

### Replay: the market played back like a tape

![Replay page: SPY hourly, daily and weekly charts above a tape-deck control panel with Go back, play controls, a date counter, chart switches and a speed dial](screenshots/00f-beta-replay.png)
*Replay plays the stored candles of one stock back at speed. Pick a stock from the row of cartridges at the top, choose how far to go back, and press play. The counter shows the date and time on the tape.*

Replay turns the stored price history into something you can watch, so a setup can be practised before it happens live. It plays one stock at a time, with any mix of the hourly, daily and weekly charts.

One clock runs all the charts. It moves through the hourly candles, and the daily and weekly candles are built up only from the hours already played. So the chart never shows anything that had not happened yet at that point on the tape. When a candle finishes, it takes its real stored values. The moving averages follow the candle that is still forming.

![Replay playing: the beam on each chart is drawing the current candle and the counter reads Playing](screenshots/00g-beta-replay-playing.png)
*While it plays, a light beam on each chart draws the candle that is forming. The charts follow the beam; when paused, they can be dragged freely.*

The control deck works like a tape machine:
- **Go back** jumps to 1 month, 3 months or 1 year earlier, or to the start of the data. The track behind it shows the years, and dragging it moves to any date.
- **Tape** keys go back to where the replay started, step one candle back or forward, and play or pause. The space bar and the arrow keys do the same.
- **Charts** switches the hourly, daily and weekly charts on or off. **Alerts** shows the alert arrows and **Averages** shows the moving averages.
- **Speed** sets which candle size the speed is measured in and how fast it goes, from one daily candle every 8 seconds up to 8 a second. The text beside it says what that means, for example "1 day every 2 s, 1 month in 42 s".

![Replay with alert arrows on the hourly and daily charts during a November sell-off](screenshots/00h-beta-replay-alerts.png)
*With Alerts on, an arrow appears on the candle an alert was for, at the moment the alert really fired. Arrows up are calls, arrows down are puts. How the trade ended is not shown, so the replay does not give the answer away.*

![Replay in candle-by-candle mode on the hourly and daily charts, with the speed dial in seconds per candle](screenshots/00i-beta-replay-candle-by-candle.png)
*Candle by candle mode: instead of forming smoothly, each finished candle appears at once and stays for a set time (8 s down to a quarter second), which leaves time to decide what you would do next.*

The page only reads data. It never places orders and never shows the account.

The Positions and History pictures use made-up example data. The real account is never shown in this documentation.

## Chart engine: Room Alerts Beta

Port 8001 is the original Room Alerts Beta and the backend behind the redesigned front end. The 8007 charts are drawn from the same candles, moving averages, ATR bands, trendlines and alert markers that 8001 computes. On 8001 every layer has its own switch, so each one can be shown alone. The shots below use SPY and turn the layers on one at a time.

![Room Alerts Beta on port 8001: SPY daily chart with every layer switched on, and the day's alerts on the right](screenshots/b01-all-layers-daily.png)
*Every layer on: SPY daily with SMA 20/40/100/200, the ±1.5 ATR zone, Bollinger bands, long-term and aggressive trendlines, alert arrows on their candles and volume underneath. The alert list for the day is on the right.*

The header picks the symbol and the candle size (1 minute, hourly, daily, weekly). It shows the live price, and its buttons open Reports and New trade. The panel at the top left of the chart is both the legend and the control: each line can be switched off, the ATR length and the zone width are chosen there, and it reads out where the price sits right now.

<details>
<summary><b>The chart layers one by one</b>: moving averages, volume, ATR zones, trendlines and Bollinger bands</summary>

### Moving averages

![SPY daily with only the four simple moving averages switched on](screenshots/b02-moving-averages.png)
*Moving averages alone: SMA 20 (yellow), 40 (red), 100 (green) and 200 (purple), with each one's current value in the key. Here SPY has bounced back above the 20 after the November sell-off and is pressing against the 40 and the 200.*

The four simple moving averages are the backbone of most strategies. Several setups only count when the price is on the right side of a given average, or when the averages are stacked in order. Above each chart the order of the averages is written out (for example "20 > 200 > 40 > 100"), so the stack can be read without checking colours.

![SPY weekly with moving averages and long-term trendlines over two years](screenshots/b03-weekly-averages-trendlines.png)
*The same averages on weekly candles, with the long-term trendlines added: two years of SPY, with the 2025 sell-off and recovery and the latest pullback to the 40-week average.*

### Volume

![Close-up of SPY hourly candles with the volume bars underneath](screenshots/b04-volume.png)
*Volume under every chart, coloured by the candle's direction. The heaviest bars come at the sell-off low on the 16th and during the rally that followed.*

Volume is drawn under the candles on every timeframe. The strategies use it as a filter, for example by comparing the trigger candle's volume with the candle before it, and the alert detail records that comparison.

### ATR zones

![SPY daily with only the ATR zones switched on: the 20-day average plus and minus 1.5 daily ATR](screenshots/b05-atr-zones.png)
*ATR zones alone: the daily 20-day average plus and minus 1.5 daily ATRs (pink). The panel reads "Now +0.94 ATR from the 20-day, ATR 20 = 12.47" and marks each band as Normal, High or Low.*

ATR (average true range) measures how far a stock normally moves in a day. The zones mark how stretched the price is against its 20-day average in ATR units. Beyond the upper line is the high zone, beyond the lower line the low zone. The ATR length (5, 10, 14 or 20 days) and the width (1x to 3x) can be changed. The read-out gives the current distance, and the 1x to 3x chips turn to "High" or "Low" when the price is past them. The bullish/bearish report and the 8007 charts use the same zones.

### Trendlines

![SPY daily with only the long-term trendlines switched on](screenshots/b06-long-term-trendlines.png)
*Long-term trendlines: a 252-day search that keeps the top three lines per side. Each one is drawn for the time it was in use.*

![SPY hourly with only the aggressive trendlines switched on](screenshots/b07-aggressive-trendlines.png)
*Aggressive trendlines on hourly candles: every swing high is joined to the next swing high, and every swing low to the next swing low. No wick may cut through a line until a candle closes through it. Green lines are resistance and red lines are support; broken lines are kept.*

There are two trendline engines, because they serve different strategies. Long-term lines are few and slow: they mark the levels a daily or weekly breakout is measured against. Aggressive lines are many and fast: they catch the hourly ruptures that the "Trendline Rupture" strategies alert on. The Scout tab checks the aggressive lines on 18 symbols every 20 seconds.

### Bollinger bands

![SPY daily with Bollinger bands, SMA 20 and SMA 200](screenshots/b08-bollinger.png)
*Bollinger (20, 2): the dotted bands are two standard deviations of the close around the 20-day average (yellow), shown here with the SMA 200 for context. The bands opened wide during the November sell-off.*

</details>

### Alerts on the chart

![Beta alert room with the history list of alerts on the right of a USO hourly chart](companion-apps/screenshots/01-beta-alert-room.png)
*The alert room: the chart on the left and the alerts on the right, filtered by today or history, symbol, state (developing or confirmed) and candle size. Priority alerts are outlined in orange.*

![Alert opened in the beta: the chart jumps to TNA daily with the alert marked, and the panel shows what to buy](companion-apps/screenshots/02-beta-alert-detail.png)
*Clicking an alert moves the chart to that symbol and candle size and marks the trigger candle. The panel shows the contract guide and a picture of the chart stored at the moment of the signal.*

A developing alert is one whose candle has not closed yet. When the candle closes, the list shows whether the alert was confirmed or "Not completed" because the candle reversed.

![Correlated alerts grouping several strategies that agree on one symbol](companion-apps/screenshots/03-beta-correlated-alerts.png)
*Correlated view: when several strategies fire the same way on one symbol, they are grouped into one alert with a score. Here AAPL has six bearish strategies agreeing across weekly, daily and hourly candles.*

![Scout tab listing trendline breaks and symbols near a trendline](companion-apps/screenshots/04-beta-scout-trendlines.png)
*Scout: the candles breaking an aggressive trendline right now, and the symbols within 0.5 ATR of one, with the number of touches.*

![Bullish or bearish today report for every symbol, with USO explained](companion-apps/screenshots/05-beta-bullish-bearish-report.png)
*The "Bullish or bearish today" report puts the layers together. Each symbol gets a lean from its moving averages, ATR zone, floor or ceiling, today's alerts, the end-of-day candle, the week and the trend vote, and every reason is listed.*

## Results: the original dashboard

Port 8000 is the first Room Alerts app and still runs the scanner. Every alert is bought on paper at real option bid and ask prices, in several books with their own rules. The dashboard keeps score per strategy, and a day only counts once every contract bought that day has been sold.

![Alert board with the day's alerts; priority alerts are highlighted in orange](screenshots/02-alert-board.png)
*The alert board: every alert of the day with its strategy, candle size, trigger candle, price and confirmation. Priority strategies are outlined in orange.*

![Top of the strategy leaderboard: seven strategies in profit, led by First Red Candle at +$601](screenshots/18b-strategy-leaderboard-top.png)
*The top of the strategy leaderboard for one week (Nov 2 to 6, simulated every-signal book): First Red Candle +$601 at an 80% win rate and a profit factor of 7.91, Normal Gap +$529, and Gap Floor Rupture +$491 with 3 wins and no losses.*

![Strategy Calendar for Daily Bearish Hanger: +$634 realized, +100.8% return on premium](screenshots/19-strategy-calendar.png)
*Daily Bearish Hanger, a priority strategy, from Oct 1 to Dec 14: +$634 realized on $629 of premium (+100.8%), 3 wins and 2 losses, and a best day of +$642.*

![Strategy Calendar for Hourly Bearish Trendline Rupture: +$496 realized, five winning days out of six](screenshots/24-strategy-calendar-hourly-trendline.png)
*Hourly Bearish Trendline Rupture, the priority strategy built on the aggressive trendlines above: +$496 realized (+23.0%) from 12 contracts with 8 wins, and five of its six trading days in profit (best day +$269). Broker name replaced.*

These results come from the simulated every-signal book: one contract per alert, using the paper account's contract choice and sell rule. They are not real-money fills. The samples are still small, and the app labels them that way ("Very Low Evidence", "Experimental"). The strategies that hold up are the ones promoted to the priority list that the front end highlights.

Behind these pages the dashboard also has a market replay that rebuilds any past session candle by candle. It also has plain-language definitions of every strategy, pre-registered experiments with a fixed minimum sample, a contract picker ranked by Greeks and liquidity, and Sharpe and performance rankings by strategy, ticker and sell rule.

## Companion apps

The same server also runs a testing copy of the beta, where new chart layers are tried first, and a Strategy Studio with its Learning Book and Course Alerts. In the Studio, strategies from a trading course and other sources are written down, checked against Claude's worked examples on real charts, and scored as live alerts. New ideas move from the Studio to the testing beta (8002), then to 8001, and then to the front end. See [companion-apps/README.md](companion-apps/README.md).

## Outputs

The app produces no document exports. Its outputs are the alerts themselves (with an optional browser notification), the paper and simulated trade books, and the results pages, which are recomputed from the trade records on every load.

## How it works

- **Front end (8007)**: Room Alerts Beta is a single page built with three.js (WebGL 2): the scene, titles and buttons are 3D, and the chart, positions and history panels are HTML laid over it. It reads the same alerts, candles and live quotes as the rest of the app. It also has an example mode with made-up trades for demonstrations.
- **Chart engine (8001)**: a Python service under uvicorn that serves the candles (1 minute, hourly, daily, weekly), computes the moving averages, ATR zones, Bollinger bands and both kinds of trendlines, and draws them with TradingView Lightweight Charts plus custom layers. It reads the same alerts, option chains and paper trades as port 8000.
- **Hosting**: runs on a separate machine outside the Proxmox cluster, reached privately over Tailscale. The app is a Python FastAPI application served by uvicorn. The same server hosts related workspaces and a Grafana instance.
- **Market data**: candles, option chains and quotes come from a broker market-data API. The app keeps track of which data plan produced each record. A selector at the top of every page picks which data configuration's results are shown, and records from different plans are never mixed in one figure. Stored daily history goes back to August 2022.
- **Scanning and alerts**: strategies are evaluated at candle closes (hourly, daily 5 minutes before the close, weekly on the last trading day). Each alert stores its trigger candle, a market-context snapshot and a later full-market confirmation.
- **Trading books**: every alert feeds several paper books (a broker paper account and simulated books with different filters and sizing). Sell rules (take-profit multiples, stops, time exits) are applied per book and logged with versioned configurations, so any trade can be traced back to the exact rule set it used.
- **Research layer**: experiments are defined in a registry before results are read, results are recomputed from trade records on every page load, and incomplete days are held back. Broker news and Yahoo Finance headlines are shown for context only and never feed a trade decision.
- **API**: a JSON API behind the pages.

## Broker: Alpaca

The broker behind Room Alerts is [Alpaca](https://alpaca.markets). Alpaca is a brokerage built around an API: there is no trading screen that I have to click through, and every quote, order and account figure is a request that my own code sends. That is what makes this project possible. Room Alerts uses Alpaca for two things:

- **Market data**: the candles, the option chains and the option bid and ask prices come from Alpaca's market-data API. Each stored record keeps the data plan that produced it.
- **Orders**: a buy is sent to my Alpaca account as a limit order. It fills at my limit or better, and it waits until it fills, I cancel it, or the market closes. Sell limits rest at Alpaca, so they keep working even when the app's own automatic selling is switched off.

I put a few rules around that connection, because a mistake here costs real money:

- **The page never talks to Alpaca.** The browser sends a request to the app's own server. The server passes it to the trading services, and those services hold the broker connection and do every check. Nothing in the page can reach the broker directly.
- **A buy takes two steps.** I choose the contract, the quantity and the limit price. Then a review screen shows the exact contract, the limit, the most I can pay and the sell rules. The order goes out only when I confirm it there.
- **A retry cannot trade twice.** If the answer to a sell request is lost, the page asks again with the same key, so the same contract is not sold a second time.
- **Stale information is labelled.** If an alert was confirmed or withdrawn while the buy window was open, the window says so. If the account balance is not fresh, the page marks it as possibly out of date.
- **Practice never reaches the broker.** The simulation and the show reel answer their own requests inside the page with made-up money. The server also refuses every order that comes from those pages.

## Tech stack

three.js (WebGL 2) for the front end; Python, FastAPI and uvicorn; TradingView Lightweight Charts with custom layers (moving averages, ATR zones, Bollinger bands, long-term and aggressive trendlines, alert markers, volume); HTML and vanilla JavaScript; broker market-data, options and paper-trading APIs; broker news and Yahoo Finance feeds; Docker Compose; Grafana; Tailscale.
