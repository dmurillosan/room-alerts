# Room Alerts: companion apps

The apps that run next to the main Room Alerts dashboard on the same server: a chart-first beta alert room, a testing copy of it, and a Strategy Studio where I turn trading-course lessons into strategies, check them against real charts and track how they would have done.

The main app on port 8000 is documented in [../README.md](../README.md). This page covers only what the other ports add.

## Overview

| Port | App | Role relative to the main app |
|---|---|---|
| 8001 | Room Alerts Beta (original) | The chart engine behind the front end. Documented on the [main page](../README.md#chart-engine-room-alerts-beta). |
| 8007 | Room Alerts Beta (redesigned) | The front end of the project, with three charts and alerts on one page plus Positions, History and a market Replay. Documented on the [main page](../README.md#front-end-room-alerts-beta). |
| 8002 | Room Alerts Beta · Testing ("Beta Lab") | A copy of the beta used to try new chart features first. It adds extra "lab lines" and drops the order history and reports. |
| 8003 | Strategy Studio | Strategy authoring and learning: draw on charts, review Claude's worked examples of each strategy, answer open questions about ambiguous rules, and weigh options claims against my own data. |
| 8005 | Learning Book | The same Strategy Studio server, opened on its textbook page. |
| 8006 | Course Alerts | The same Strategy Studio server, opened on the alerts generated from those strategies, with their accuracy. |
| - | Live Trades | The real-money positions page. Not shown here. |
| - | Grafana | Dashboards linked from the main app's navigation; not documented here. |

The workflow between them is a pipeline. Lessons from the sources I study are collected in the Learning Book and the Studio. A strategy is defined, and Claude finds examples of it on past charts that I validate or deny. Its live alerts are then scored in Course Alerts. A claim that holds up becomes a candidate for the testing beta (8002), and only after that for the beta I trade from (8001); nothing skips the lab and goes straight to the traded beta. The Studio states that rule on its Options tab.

## Walkthrough

### Learning Book

![Learning Book table of contents: a dated edition with its foundations chapters](screenshots/15-learning-book-contents.png)
*The Learning Book's table of contents: a dated edition whose foundations run from candles and charts through moving averages, gaps, the trading day, options basics, the greeks and risk. Beyond the foundations it also holds the strategies, the options strategies, the toolbox, general rules and a glossary. (Source names generalized.)*

The Learning Book is the textbook behind the Studio. It is written in my own words from every source I study, each lesson summarized rather than reproduced, with a pointer back to where it came from so I can check it. It has foundations, every strategy, the options strategies, the toolbox, general rules, a glossary and a section on how the program uses each lesson. It is regenerated as an edition with a date and time.

### Strategy Studio: authoring strategies

The Studio is where a strategy starts. On the free board I draw on any chart. A context box marks the range I am reasoning about, a signal marks what makes it a strategy, and the context marks what makes it worth alerting. I then attach the chart to an idea as an example or a counter-example. A moment can be pinned (the "Pinned" chip at the top) to come back to it.

For each strategy drawn from the sources, Claude finds examples on real past charts and explains why each one fits. The Review tab lists the strategies with how many examples have been reviewed, validated or denied, plus a confidence spread. Opening an example draws it on the chart. The panel then shows each rule ticked or crossed with the actual prices, the context checklist with a note of where in the source each item comes from, and how the stock moved afterwards (next candle, end of day, next day, best and worst move). I go through them with keyboard shortcuts and validate, deny or correct each one.

The rules in the sources are often vague, leaving a threshold or a condition open to interpretation. The Learn tab turns each ambiguity into a precise question instead of a guess: it states what is unclear, gives the evidence for each reading and a pointer to where it came up, and says what to mark on a chart to settle it. I answer by drawing or in words, which fixes how the rule is implemented.

The Options and Tools tabs keep the reading honest. The Options tab collects the claims the sources make about contract choice, the Greeks, implied volatility, exits and sizing; the Tools tab collects the indicators and pieces of math. Each is tested on the stored candles and option quotes, and labelled "Works on our data", "No edge on our data", "Our data says the opposite", "Can't test yet" or "Not measured yet". A tool with no edge as a trigger can still be kept as context or as a ruler, and the entry says which.

### Course Alerts

Course Alerts runs the strategies drawn from the sources as live scanners, the same way the main app runs its own. Each alert carries its status, tags such as Stale or Bounced, the move over the next three days, and a pointer back to where the rule came from. They are measured on the stock's move only, without option prices. A hindsight check compares how often each setup fired live against how often it appears when the whole month is re-scanned, and only what fired live counts. A hit can be defined several ways — next-day close, same-day close, next candle, three days later, +1% before -1%, or the strategy's own exit — and small samples are flagged. The panel also lists the sources that produce no alert at all and why, for example one that only teaches selling options on implied volatility.

### Room Alerts Beta · Testing

The testing beta is the same alert room with extra chart layers under "Lab lines": today's ATR range, a 3x ATR stop, a Keltner channel, last week's high and low, VWAP, and EMA 9 and 21. It has no order history, no reports and no correlated filter. New chart features are tried here first. It looks almost the same as 8001, so it has no screenshot here.

## How it works

- **Hosting**: all apps run on the same separate machine as the main app, outside the Proxmox cluster, reached privately over Tailscale. They run as containers. The main app's root page lists them as workspace tiles.
- **Beta apps (8001, 8002)**: Python services under uvicorn that read the main app's alerts, candles, option chains and paper trades, so all three views show the same alerts. Charts are TradingView Lightweight Charts with custom layers (ATR zones, automatic and aggressive trendlines, lab lines, alert markers).
- **Strategy Studio (8003, 8005, 8006)**: one uvicorn service with three entry ports. The board, example reviews, answers and pins are saved through the Studio's own API. Course strategies are scanned against the same stored candles, and their results are measured on the stock move.
- **Claude's role**: in working sessions, Claude reads the sources, proposes worked examples with a confidence score and raises the open questions. I review all of it in the Studio, and nothing it proposes reaches trading without passing the lab first.
- **Real money**: the live account is kept out of this documentation.

## Tech stack

Python, FastAPI and uvicorn, Docker Compose, HTML pages with vanilla JavaScript, TradingView Lightweight Charts, broker market data and options quotes, Claude for reading the sources, worked examples and open questions, Tailscale.
