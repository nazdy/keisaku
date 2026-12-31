# Keisaku changelog

What changed in each version of Keisaku, newest first.

<!-- For the developer: the version lives in keisaku/VERSION, and
`packaging/release.py bump` adds a section here. `release.py publish` copies the
top section into the GitHub release notes (testers see it in the update pill)
and puts this whole file on the release repo, so every line is written for the
trader: what changed for you, not which function moved. -->

## 0.5.12 — 2026-12-31

- **Ask your own AI app about your trading.** Settings › Ask Keisaku › In your own AI app connects Claude Desktop, Claude Code, Codex, Gemini CLI, Antigravity, Cursor, VS Code or Windsurf with one click. It is free on Keisaku's side, runs on your own plan, and can only read: it never changes a lock, a setting or your journal. It still answers during a session, with a trade open or a lock on. What it looks up goes to that app's AI company.
- **See that the connection works.** Copy test prompt gives you a question to paste into your app. Last used shows which app read Keisaku and when, and Recent calls lists what it looked up.
- **Your own scripts can read Keisaku too.** Switch on Your own scripts for a private address on this PC, with a token and starter code in Python and JavaScript. It is off until you turn it on.
- **Questions across many sessions.** A connected app or script can now filter your trades by result, side and more, with win rate and profit factor worked out, and read a run of sessions day by day. A built-in cookbook tells it what each figure means.
- **Ask Keisaku knows what you are asking about.** The chat shows its subject, such as this day, a trade or you overall, with one-click questions for it. The Journal has Ask buttons for a day, trade or week, and searching your notes finds more.
- **The live tape has seven states**: Extreme volatility, Whippy, Strong trend, Choppy, Slow trend, Calm and Dead. Extreme now ends when the market calms down, while the volatility card still says the day was extreme.
- **Today against your typical session shows more.** Watching lists habits that may cost you but are not proven, and they never count towards the grade. Win rate and how your winners and losers were handled are listed too.
- **Timing, on Statistics.** Edge & timing is now Timing: your pace on good and bad days, then money by time of day and trade number, per trade or in total, and each weekday's average session. Faded rows could be chance. Findings moved to Behaviour.
- **Make main and Retire, on Settings › Accounts.** Both ask first. Make main also asks what the old main becomes. A retired account is no longer judged and hides from today; its past trades stay measured.
- **You by market: stacking conditions gives one row of figures**: per trade, your usual, win rate, trades a day and how many trades are behind it.
- **What is costing you lists habits only.** Money results, such as being down on the day, are left out.
- **Shorter help.** Most notes behind the (i) on the dashboard, Statistics, Market, Journal and Settings are short rows instead of paragraphs. Lock and data warnings stay in view.
- **The Tape is easier to read.** The line above the video shows the trade, its dollars and points, entry and exit, time held and behaviour. Highlights has a dollar column, filters by winners, losers and what you wrote in the Journal, and no longer shows ladder, lock, alert or snap columns. Alerts and locks are still on the timeline.
- **Trade notes open with less on top.** The trade is named once, and Stop history lists each stop without the extra line of details.
- **Alerts say what is wrong and what it costs you.** Each one starts with its kind, such as Tilt & revenge or Bad market conditions, then today's number and your own dollars, then one thing to do. When your history does not prove a cost, the alert says so instead of giving a figure.
- **A bad day names each new habit.** Once a session has gone bad, Keisaku tells you when something new starts, such as a losing flurry, winners handed back or a bigger size, instead of repeating the same two reminders. At most five new ones an hour.
- **Lock yourself out for a 5-minute break.** When the Session risk card says Step away, Start 5 min now asks whether to lock live orders for five minutes or only run the timer. Nothing locks until you confirm, it comes off by itself, and it never shortens a lock that is already on. Settings open again when it ends. It needs your locks on and the padlock allowed.
- **Alerts and pop-ups now mean two different things.** An alert is a Windows notification. A pop-up shows on the dashboard. Each row in Settings › Alerts is Alert + Pop-up, Pop-up only or Off.
- **Risk, stop & exit management** is shorter to read: “Did you keep risk in line?” leads with three figures, with the rest under Show details. Grades allow for lopsided results. Very tight stops count with at least a third of your usual stop risk, and the tooltip tells you how often. Widening and holding past your first stop are compared with closing 0.05 tR beyond it.
- **Risk, stop & exit management, on Statistics › Trade management.** Shows whether cutting losers, closing winners early, or moving or widening your stop paid, against leaving each trade alone. Every trade counts once, measured against the risk it planned, with the dollars beside it, and it says how sure it is. The first time you open it, it reads your older sessions in the background and shows how many are left.
- **Stop widened is judged against your own first stop.** The pop-up and the Coach line now ask whether widening paid against leaving that stop alone, not against your other trades. Moving a stop away counts only when it puts more at risk than you planned.
- **Planned risk counts the whole first order.** An order that filled in pieces was read as only its first piece, so trades looked riskier than planned and winners handed back too small. Time with no stop on part of a trade now reads as unknown risk.
- **The Journal says so when price went past your first stop** and you were still in, with what that made or cost. It no longer judges that close as if the stop had held.
- **Locks react faster while Keisaku is busy** measuring or rebuilding pages. On Strong, waking your PC from sleep no longer makes Keisaku think it was stopped.
- **"This market, for you" is now one shorter box.** It shows the overall call, the one setup that matters most if you go long and if you go short, and the readings that matter most for you right now, each with its dollars a session and how many trades are behind it. Readings in the box are no longer repeated underneath. The card also says which VWAP it means: 24H, RTH, Weekly or Monthly.
- **The Balance tile in Bigger picture names what it judges.** It could show your result for the last 3 days' value under "1 of 3 frames". Each reading now has its own verdict.
- Market readings and alerts now name the 24H VWAP, RTH VWAP, Weekly VWAP or Monthly VWAP they use.
- **The Coach explains more.** Short notes on trading without a stop, widening a stop and getting out early, shown only when your own history says the habit costs you. Ask Keisaku has new trading-psychology insights too.
- **Your readings is easier to scan.** On You by market, each reading's name now stands out from the rows under it, and each reading sits apart from the next. Four names are clearer: Timeframes in balance, Market state, Overnight volatility so far and Size of 1m moves.
- **Advice that fits the problem.** Pop-ups and Coach lines now give one small act for what is going wrong, instead of "slow down" or "stand up for five minutes". Where your history has your own number, such as your pace on your best days, the line says it. When alerts fire has not changed.
- **"This market, for you" waits until it has read everything.** Just after a start it could show a verdict from only some of the readings, and then change it. Now it says "Reading your history" until the full answer is ready.
- **"Better for you" must still be true lately.** A market reading, and "This market, for you: Leans better", now counts as better only while your newest sessions still show it, as worse always did. Settings › History has a switch, Better must still hold. The Coach and the Environment card now count the same readings.
- **"This market, for you" suggests half size only when your own results back it.** Until your last sessions show that a market leaning worse really is worse for you, it shows the lean and gives no advice on size. Proven lines only, in Settings, asks for full proof first, as it does for the Coach.
- **Setup asks whether to show advice that is likely but not yet proven on your history**, and suggests Yes or No from how many sessions you have. If you already use Keisaku, your setting stays as it is.
- **Market readings now ask whether you make money there**, not only whether it is worse than usual. A market that is worse for you but still pays is amber, says "still pays", no longer tells you to trade half size, and alerts you only at Also likely. Best for you and the "Your kind of market" pop-up are now only for markets where you make money. A market that is better than usual is blue, unless you still lose money there: losing less than usual gets no colour.
- **The dashboard shows your last 10 sessions** (it was 7 calendar days, so about 5). The days sit on one row that scrolls sideways when the window is narrow. Settings › History › Advanced changes the number.
- **The dashboard keeps up.** For you and Current volatility on finished days are no longer read again every minute, the session in progress is read first, and the day type no longer re-reads weeks of bars every minute, so the page refreshes in a second or two instead of up to a minute.
- **Past days are there right after a restart.** For you and Current volatility on finished days are now saved on your PC, so they show within seconds instead of being worked out again over several minutes. If something they depend on changes, the card says "Updating", or "updates after 17:00 ET" during the cash session, instead of showing an old number.
- **Switching days is much faster.** Keisaku reads the days on the page ahead of time, outside the cash session, newest first and then your other markets, and uses less memory doing it. A day you click is read before the ones it is reading ahead, and never twice at once.

## 0.5.11 — 2026-12-19

- **"This market, for you" leads the Environment card.** Your verdict sits on one line with session dollars first, setups have their own tooltips, and when nothing is proven yet you get a quiet tally per direction instead of a verdict.
- **Bigger picture is shorter.** Collapsed, it is a title line and a row of short readings, each with a good or bad sign where your record grades it.
- **Today against your typical session is graded only on habits your history proved cost you** (pace, fast re-entries, retries, round trips, your early tell). Other measures still show, without a pass or fail, and until your history is measured nothing is graded.
- **For you opens instantly on days you have already looked at**, instead of being read again every time.
- **Day type says "Reading…"** while your record for it is still loading, not "No record yet".
- Settings › Alerts and Lock rules drop two notes that added nothing.

## 0.5.10 — 2026-12-18

- **Down on the day, you can still set up your accounts.** Settings › Accounts now takes a new account as main, copier or independent and lets Main move to it, and Show and Measured still save. Removing an account, making one a backup or raising a limit still waits for the 17:00 ET close.
- **No locks on, no freeze.** If neither the locks nor the padlock is on, being down no longer freezes Settings: there is nothing to protect.
- **Bigger picture shows your verdict per row.** For you on the Environment card is split in two: "Your trade" (long or short, stops) and "The market, for you". Each fact is said once, and a volatility row shows only when it says something about you.
- **Market readings have plain names**, and Best for you / Worst for you add a "Likely" tier for readings that are close but not yet proven. A Try line shows only on proven ones.
- **Reading your history shows a loader**, and says so when it is stuck instead of spinning.
- Keisaku runs lighter in the background: a check that could rebuild your whole trade history twice now reads it once.

## 0.5.9 — 2026-12-18

- **Best for you and Worst for you** on You by market: the market conditions and setups where your session results are clearly better or worse than your normal, drawn as icons with the dollars a session. Only what passes a luck check across every reading tested, and still holds lately, makes the list. "Nothing proven yet" is a real answer.
- **Market readings are judged more carefully.** A market condition that rested on very few sessions could read as proven, so some Market conditions alerts may now speak less often. The tiles on You by market keep their colours.
- **Keisaku Tape can record your voice** while it records the screen (Settings › Tape recorder › Microphone). The player has a mute, and a shared clip leaves your voice out unless you tick "Include my voice". The video always wins: a microphone problem never stops a recording.
- **Right now** (Environment card) gives a verdict only when it was proven on sessions it had not seen, shows how often it was right, and says so plainly when you trade too rarely for one. Calm and Choppy describe the tape and never tell you to stop.
- **Coach tape lines describe, never forbid**: Calm tape, quiet starts and no-direction days are said as they are.
- The Environment card shows its four tape chips on one row, and Expanded conditions is now one of the For you rows.
- Patterns in your history are checked on a rolling basis: each session is judged only by what Keisaku knew before it.
- **Backup & sync** reads a finished day from your other PC, and a day built before its ticks arrived is never kept stale.
- Tape recordings line up with the session clock (they ran about a second late).

After this update Keisaku re-reads your market history once, in the background (a few minutes).

## 0.5.8 — 2026-12-14

- **Market conditions** is a new alert category: market readings your own history shows cost you (trend, value, VWAP, day type, tape, speed), judged on your results per trade and per session, and only those that are proven. Its Advanced switches control the personal condition alerts and the Extreme volatility pop-up. The records rebuild by themselves outside market hours, so they are ready at the open.
- **Tape** is now one reading with six states: Extreme, Whippy, Good to trade, Slow trend, Choppy and Calm (little range, no direction; it was "Dead"). Whippy uses your own usual stop, and the card says whether your stop really gets hit more in it, checked on your trades in that market.
- **ES and gold** are judged against their own tape cut-offs, not Nasdaq's. Switching markets on the dashboard re-reads everything for that market.
- **History & Coach** (Settings) is reworked: your history, **What is costing you**, and the Coach by message type, with a switch for each line. Settings › Alerts has one pop-up switch per category, and each issue's grade sits in Advanced.
- Shorter pop-ups and Coach cards; each card's category is a chip after the headline.
- **You by market** shows this week's value, and judges each kind of market by session as well as by trade.
- Your **Main** account is now the one account everything follows: the lock judges it and the alerts, history and dashboard watch it. They could split before if the Main changed.
- Steadier: the dashboard rebuilds apart from the alerts, a lock that ended while Keisaku was closed is released, and a short data gap no longer blanks the day type.

After this update Keisaku re-reads your history once, in the background (a few minutes).

## 0.5.7 — 2026-12-09

- Settings › Alerts: **Alert categories** are now the common trading mistakes, as The Mental Game of Trading names them: **Tilt & revenge**, **Fear**, **Greed & overconfidence**, **Impatience & overtrading** and **Overall tilt**. Each is Off / Lower / Standard / Higher / Highest, and the setting picks which of your tipping points speak: Lower only the costliest, Standard the proven ones, Higher the likely ones too, Highest every one. Each row shows what will speak, in your own numbers, with your early tell under the mistake it reads. Every pop-up's title now starts with its category.
- **Pop-ups** is its own card: Tipping points, Tilt score, Early tell and Closing winners too early, each on or off. Off keeps it on the dashboard, with no pop-up.
- No more "$X from your lock" heads-ups. A warning about going into a lock is not an alert: the alerts say the actual problem, and the lock acts on its own. Tipping points a lock rule covers now follow their category like the rest.
- **Answers at any trade frequency, one standard.** The with/without test on trades (`grading.vs_rest`: a group's trades against your others, a dollar figure a trade, read between sessions so no one day carries it) now grades the stop alerts, the Coach's no-stop and widened-stop checks, and every Journal compare group (Clearly / Very likely / Leaning / No sign; "few" under 10 trades, was 20). The Coach's clean-day lines scale to your pace (5 trades at a busy pace, as few as 2 at a slow one). Counts sized to a 40-a-day trader scale to yours, and every Coach check carries a grade (from the grading merge).
- **Cutting winners shorter as the day goes on** is now judged on winners inside each day (a day's later winners against its earlier ones), from two winners a day, so a trader taking a few trades gets an answer; it needed six winners in one day before. The live Coach line reads a day from as few as two winners at a slow pace.
- New stop alerts: **No stop working** (Impatience & overtrading) and **Stop widened** (Greed & overconfidence), on each new such trade, against what your days with one have finished. Judged on your trades, not your days (those trades against your others, a dollar figure a trade), with the same grades as every page, so a trader who trades less still gets an answer: Standard speaks at Very likely, Higher at Leaning, Highest every time, saying how sure your history is.
- **Alert level** now moves every category a step: Less one quieter, More one louder, A lot more two.
- New **High risk** pop-up (Overall tilt, with Tilt score on): when your alert score reaches the top band, once until it falls back. Higher and Highest say it a band or two earlier.
- Down on the day, off the high and giving back a green day are no longer categories: they are the result of the mistakes, so they follow your alert level. A setting saved under the old categories carries over to the new one it went into.
- Each tipping point still has its own switch under **Advanced: each alert**. Bad-day mode sits in **Alert level**.
- New **Bad-day mode** (on by default, in Alert level): once a day has clearly gone bad (Full tilt, or half your daily limit lost), the rest of the session runs at A lot more with every trigger on, and repeats every 15 minutes while it is still true. One pop-up says when it starts.
- New **Your lock is waiting** pop-up: when your daily limit is reached but you are holding a position or orders, Keisaku says it cannot lock until you are flat, and again every 3 minutes.
- New tipping point: **flips straight after a loss in 10 minutes** (stop-and-reverse never passes through flat, so the re-entry counts missed it). It starts off.
- Journal: **MFE / MAE** on a trade with more than one contract now shows the whole position's best and worst, on the contracts you held at each moment (the one-contract figure is in the (i)). The trade list's MFE no longer counts contracts you had not added yet or had already closed.

## 0.5.6 — 2026-12-03

- Environment card: **For you, right now**, **Personal market matrix**, **Day type**, and **Current volatility** (including your usual stop and high-vol record) now populate for ES and GC as well as NQ — both for ES/GC traders and when switching the market toggle.
- Multi-market and gold traders' ES/GC trade history now feeds **You by market**, **For you**, and **Current volatility** automatically instead of being filtered to your main instrument alone.
- Market history for NQ, ES and GC now backfills automatically in the background from your Sierra tick files, so volatility percentiles and higher-timeframe context populate without manual setup.

## 0.5.5 — 2026-12-03

- Environment card: new **Current volatility** panel beside "For you" showing 5m, 15m and Today (RTH) range against normal, a 3-day backdrop, stop room, and your high-vol record — plus one Extreme volatility pop-up when range holds over 2.5× normal for 20 minutes (toggleable in Settings › History & Coach).
- Environment card: **Personal market matrix** strip above "For you" ("Right now" intraday and "Today's outlook" at the open) that automatically picks the 1–3 independent market factors that separate your own history out-of-sample, plus red/amber/blue verdict colours ("Worse for you" in red, "Leaning worse" in amber, "Better for you" in blue).
- Environment card & Market page: live and archived **Dalton day types** (Range day, Breakout that stalls, Trend day, Neutral day) with your entry-time record on "For you" and prior-value choice in Settings › Instruments.
- Settings › Alerts: toggleable session pop-ups (Closing winners too early, Open check) and a complete session replay timeline.
- Settings › How it works: new Personal market matrix breakdown showing what feeds it and how it auto-syncs.
- Locks: a lock refused because you were in a position now retries cleanly the moment you go flat, without post-cooldown ambushes.
- Usage stats now include anonymous crash reports: when Keisaku or a page fails, the kind of error and where in Keisaku's code it happened, never the message, your trades, P&L or accounts. The same Settings › Status › Usage stats switch turns them off.

## 0.5.4 — 2026-12-02

- Environment card: "For you" rows judge your record on each reading (tape, speed, 5m/15m/60m+daily trend, day type), with 1m and 5m ATR next to the suggested stop; the chart folds away.
- Short tooltips on every Environment reading and on the You by market tabs.
- Market page: switch between NQ, ES and GC on both the Market view and You by market.
- Contract roll on non-trading days now follows volume, so fewer sessions land on a thin contract.
- Anonymous usage stats (which pages and buttons get used, never trades, P&L or accounts) are now on by default. Turn them off any time in Settings > Status > Usage stats.

## 0.5.3 — 2026-12-01

- New Market page: the session's trend at three timeframes, VWAPs, value areas and volatility for the time of day, in one place.
- You by market (on Market and Statistics): your $ per trade in each kind of market (trend, value, volatility), so you can see where you make and lose money.
- Value areas match your chart: full Globex by default, or RTH only (Settings › Instruments › Value areas from). The 5- and 30-day values roll day by day.
- Coach: two live market lines, the market's regime and its volatility, before and after your first trade. Switch either off in Settings › History & Coach.
- Coach tooltips are short rows instead of paragraphs.
- Locks: a stronger lock (like Bad open) now fires before a burst lock instead of waiting behind it, and you get no lock warnings while a lock is already holding you.
- Locks: a 3-minute gap between locks (set it in Settings), and the burst lock re-arms on your pace.
- Full Tilt locks only after a losing 15 minutes. Fast trading that isn't losing is an Overtrading alert instead.
- A lock that was already holding you can no longer slip open.
- The lock's record survives a PC crash, and one damaged line no longer hides which lock is on.
- Notion journal pages Keisaku creates carry your template's labels and prompts.
- Notes: Notion-style shortcuts for selected text.
- A yellow New badge marks pages, tabs and Settings steps added since your last update.
- Keisaku reads only the sessions a changed log can touch, so pages update much faster after a trade.

## 0.5.2 — 2026-11-22

- Statistics › Profile: what is costing you most, ranked by cost, with one thing to try for each. Settings › History shows the top two.
- Statistics follows your main account through time. When you promote a new main, past sessions stay read from the account that was main then, instead of rebuilding the whole history.
- Statistics loads much faster, and Keisaku uses far less memory while it sits idle.
- Accounts: a new Independent role for an account you trade separately. Its own trades can trigger lock rules.
- An account with no role is flagged on every page and never becomes your main by itself.
- Locks: no two locks back to back without a trade in between. A repeat-run lock fires once. A losing-run lock fires again only on a loss that takes the run past its cut.
- Settings lets you lower your daily limit while a freeze is on.
- The behavioural-reading and Full Tilt locks now come with a note on what to do during the wait.
- Coach: on a fast Nasdaq tape, a new line says when your stop is tighter than the room the tape needs, and to cut size rather than squeeze the stop.

## 0.5.1 — 2026-11-19

- New locks: for behaviours and tipping points, a Full Tilt lock, a profit target, a behavioural-reading lock and no-trading hours. Add one from a searchable picker (Basic / Advanced).
- Timed locks can escalate: each lock in a session runs longer than the last (for example 1 → 2 → 3 min). Type the steps any way you like, and the box reads them back.
- An account you add after today's limit was hit can't release the lock. It counts from the next session.
- If Sierra loads an account whose fills were made outside Sierra, Keisaku now reads that day's fills and judges them, instead of reading the account as $0.
- Sierra accounts named RTG… and RTSL… are recognised.
- With Strong locks, the guard restarts within a minute if it is stopped, instead of within an hour. Settings updates an older guard task for you.
- A repeat-run lock that can't start within 15 minutes of the trade that earned it is dropped instead of starting late.
- The win guard judges the whole trade, not just the last fill.
- Settings: a refused save says why, next to Save. A save shows its steps while it runs. Each lock rule has a one-line recommendation, with the reasons in its (i).
- Journal: weekly reviews (synced with Notion both ways), a trade template, a Type field (Scalp / Intraday / Swing / Spot), importing your own journal's days and trades, trade and Tape references in notes, and Trades and Compare load much faster.
- Share a trade clip: trimmed, cropped and blurred, with a trade card, at 1x–4x speed for longer trades.
- The Tape marks trades taken at Full Tilt in red. Video and picture quality can be set in Settings › Tape. Clicking a zoomed video plays and pauses it; dragging pans.
- Ask Keisaku can use local Codex models.
- The tilt meter is off by default, with a one-line status bar.

## 0.5.0 — 2026-11-12

- Ask Keisaku can run on OpenAI too: pick OpenAI (ChatGPT) under Which AI in Settings › Ask Keisaku and paste an OpenAI API key. GPT-6.1 Sol is the default, GPT-6 Astra the most capable, GPT-6 Luna the cheapest. A ChatGPT subscription does not include API use, so this needs an API key.
- Ask Keisaku in a terminal on the plan you already pay for: Claude Code and Codex CLI (your ChatGPT plan) connect in one click, next to Claude Desktop, Gemini CLI and Antigravity.
- Each connected app has Test, which starts Keisaku the way the app does and says whether it answers.
- Claude Desktop says "Restart Claude Desktop" only when it really has not loaded Keisaku yet, and Gemini CLI shows the folders it trusts: it runs Keisaku only there.
- After a lock fired, Settings no longer refuses your AI key, model, the chat's on/off switch, or connecting and disconnecting an AI app. None of them changes a limit; your lock rules stay frozen until the close as before.

- Zoom into the Tape, a trade's clip and any picture opened large: scroll the wheel to zoom in where the pointer is, hold the button and drag to move around, 0 for the whole picture again. Works in fullscreen too. A trade's entry and exit screenshots now open large in the Journal (← / → between them) instead of in a new tab.
- The Tape shows limits you set and took off without a fill: each gets its own highlight with the same footage before and after as a trade, a bar on the timeline, and a list under the trades. On by default; Settings › Tape has a switch.
- Notes are written like a Notion page: no toolbar, type / for blocks, Tab to nest bullets, numbers and to-dos at any depth, select text for bold or a link, drag a block by the grip beside it. Toggles, dividers and callouts are new. Images still drag and paste in.
- The day has a checklist of its own: the things you tick before trading, set once in Settings › Journal › Checklist and ticked each day on the dashboard or in the Journal.
- Settings › Journal shows one thing at a time: trade fields, day fields, the prep and review templates, the checklist.
- A trade's and a day's fields read like Notion's properties, with no box round each value.
- The dashboard no longer picks a "plan" out of a heading of your prep, and the next prep no longer shows lines from the last review: a template is just a template.
- A day in the Journal is now a page of its own at the top of the session: the date and what the session came to, then your prep and your review in one readable column, then the trades. The part that matters now is open; the other folds to a line. The list of sessions marks which days have their prep and review written.
- Write today's prep straight on the dashboard before your first trade; after the session, the dashboard reminds you to write the review until you have.
- Notes read crisper: Notion's text sizes, no blurred backdrop behind a page opened over the Journal, and a + beside the grip to add a block under it.
- When something was changed both here and in Notion, the day shows one line you open to compare the two word by word, with "keep all" on either side.

## 0.4.10 — 2026-11-05

- Journal: every trade now says what happened after you exited. For each exit it plays the tape forward and gives two verdicts, in green or red: within the hour (was closing right, or did you close too early or cut a good trade?) and over the rest of the session (left at your initial stop, would holding have paid?). Where a stop you moved took you out, it says whether leaving the initial stop would have done better.
- Each trade's breakdown also shows your risk at its worst (peak risk) when you scaled in or moved the stop away, the best price reached before each stop move, and how each stop order ended (filled, moved, or cancelled when you closed).
- New setting: Minimum profitable trade (Settings › Limit, risk and R, default +1.5 trade R). It is the size of winner every exit is judged against: closing short of it before price got there is "closed too early", and closing past it is a "good exit" unless the trade ran another full minimum.
- The Coach watches your stops and exits: no stop on a trade, a stop moved further away, closing winners too early, cutting good trades before the stop, moving the stop too soon, and being stopped out by a stop you moved. An exit line speaks only when at least two of today's trades were good trades cut AND holding all of them would have made more. One trade that went on to win a lot is never a line.
- Trade R is each trade's own initial stop distance, so a verdict means the same at one contract or ten; dollars follow the contracts you traded.

## 0.4.9 — 2026-11-04

- Journal: open a trade to see it broken down: entry to exit, your risk at entry, how far it ran for and against you, how well you got in and out, a candle chart with your fills and your stop, every execution, and every move of the stop.
- Trade screenshots: Keisaku can picture the Sierra chart you pick for each instrument at every entry and exit (Settings › Tape › Trade screenshots). They sit beside the breakdown, and Backup & sync's own switch decides whether they are kept in the cloud.
- The trade sheet: one stats card, the journal beside the breakdown; a Notes button on the Tape's rows; clicking a trade on the dashboard's scatter opens it.
- A lock rule now silences a tipping-point pop-up only when it measures the same thing and would act first. Losses today are no longer silenced by your losing-streak rule, so expect a few more pop-ups than before.
- "Is it still happening?" is one rule for pop-ups and the Coach, so a habit no longer flickers on and off around its third time.
- Statistics › What's changing lately is easier to read: the situation is the big word, Earlier and Lately are spelled out, and tooltips say what each figure measures.
- Three new colour themes: Carbon (true black for dark rooms and OLED screens), Nord (softer Arctic colours for long sessions) and Broadsheet (daylight paper, black ink, serif titles).

## 0.4.8 — 2026-11-03

- Your early tell (the box under the ring) now asks "is it real?" on the same fixed memory as every other pattern, not on the recency slider. A habit you fixed long ago stays your tell until your newest weeks show it gone; the slider only sets how quickly that is noticed.
- Settings › How it works: a new "Two checks" card shows the two questions behind every pattern, which one the slider changes (with a preview), and what each outcome means for you.
- Also in this update: everything under 0.4.7 below (far fewer pop-ups, and Keisaku measures your history again by itself), which was not released on its own.

## 0.4.7 — 2026-11-03

- Pop-ups are kept for what matters: a tipping point your history proves, a heads-up before one of your lock rules, a fast run of losses, the open check, and a day handed back from its high. A warning sign crossed on its own is now a Coach line instead of an interruption, so most days bring far fewer pop-ups.
- Two questions behind every pattern. Is it real: measured on your sessions with the newest counting most (a session 30 back counts half). Is it still happening: your newest few weeks, set by the recency slider in Settings, which is now called "How fast Keisaku notices you've changed". A habit you fix goes quiet; one that comes back speaks again.
- No more "worse in both halves of your history": on a long history that let old months decide what you do now. Tipping points, Coach lines, findings and the Statistics marks all use the rule above.
- Only proven tipping points pop up. One that is likely but not yet proven stays in the Coach, marked.
- The Coach shows "Far past your tipping point" in red again when you are well beyond a level your good days almost never reach.
- Starting fresh: tipping points and the open check now wait until Keisaku has enough of your sessions; with the lock off, your daily loss limit is said again once you are past it; no heads-up for a lock that has already acted today; one give-back message, not two; and the give-back line starts from your own daily limit, never a fixed dollar amount.
- After this update Keisaku measures your history again by itself, at the next quiet moment. Your settings, including alerts switched off, stay exactly as they are.
- Dashboard: full width, full-size figures, and the explanations under tiles moved into tooltips.

## 0.4.6 — 2026-11-02

- Recent sessions count more: Keisaku now weighs your history by session rather than by calendar day, so a quiet week no longer makes old habits look fresh. A slider in Settings sets how quickly older sessions fade.
- New locks: after a winning, a losing or a scratch trade. What counts as a scratch is a range, prefilled from your own trades.
- Settings › How it works redrawn: every model shows what it reads and what it feeds, your numbers as chips, and a chart of how much each session counts under your recency setting.
- The Coach can show proven lines only (Settings). Lines that are still leaning stay on by default.
- Statistics: jump links in their own bar, P&L by behaviour score, and a clearer "What's changing lately".
- Less clutter: longer explanations moved behind (i) tips.

## 0.4.5 — 2026-11-01

- Alerts speak about what you are doing, not about money: no more "% of your daily limit". Each alert names one of your own tipping points, measured on your history, with what it has cost you, and a short line under the title says what to do.
- New checks at the open (9:30 to 10:00), and an open check when your first trades run hot.
- A tipping point no longer repeats itself within the hour, and on a day you are already well green only the ones that have mattered on your green days speak. Expect fewer alerts, most of all on good days.
- New: getting back in within seconds of going flat, measured against your own quickest re-entries. It shares one voice with the existing fast re-entry alert, so you never get both.
- The Coach now has cards for trying the same trade again, a losing flurry, the open, and re-entering within seconds.
- Statistics, Settings and the Journal are reorganised: tabs, trend strips, a read-only Tipping Points page, and group comparisons in the Journal.

## 0.4.4 — 2026-10-30

- New: keep your Tape off your disk. In Settings › Tape you can choose how many days a session stays on this PC; after that it is played from your Backup & sync folder instead. A session only leaves this PC once Keisaku has checked that every file is safely in the folder, and never before it has been cut into its full tape. The default is to keep everything, so nothing changes unless you set it.
- Settings › Tape shows whether a Backup & sync folder is set and Tape backup is on, with the fix beside each, and hides "Try it" once this PC has recorded with no problem.
- Fixed: in the Keisaku panel, starting the dashboard for your phone or another PC ([2]) while it was already running closed the window before you could read why. It now replaces the running one and keeps the window open.

## 0.4.3 — 2026-10-28

- Fixed: the Journal's video player could get stuck replaying the same moment over and over, the same loop the Tape had in 0.4.2. Both players now play straight through your footage.
- Fixed: if you trade gold, or another instrument Keisaku had no tick data for, or you trade MES without having picked it as your main market, the Coach card was missing from your dashboard. The Coach now speaks for whatever you trade. Without tick data it leaves out only the lines that need it, such as how much of each winner you kept.
- Fixed: on days with only a few trades, or with no tick data for what you traded, there was no daily report. Those days now get one, with your account's dollars, and it says why there are no points.
- Fixed: the dashboard's risk ring could read one of your copy accounts instead of the main account you chose. It now reads the same account as the Tape and the Journal.

## 0.4.2 — 2026-10-28

- Fixed: on the Tape, watching a session that is still recording (or has not been joined into its full tape yet) could jump back about a minute and replay the same stretch over and over, so a trade's clip never reached the entry. It now plays straight on from one minute of footage to the next.

## 0.4.1 — 2026-10-27

- Fixed: the Coach could say the same thing twice. When a reading had both its own line and one of your tipping points (for example fills per 10 points of range), you got two cards, and two entries in the "needs your attention" box. Each measurement now gets one card, with your tipping point and what it has cost you under its "why?".
- Cleaner Coach cards: the "From experts" note and its "Try" are no longer boxes inside the card, and in the "needs your attention" box the detail folds under "Why, and what to try" so the problem and what to do come first.
- Clearer explanations everywhere a behaviour is named (Statistics, Settings, the dashboard, the reports): hover one and it now says what it is and how it is counted, in plain words. For example, a snap re-entry is getting back in within 2 minutes of closing a trade, and a winner handed back is a trade that ran a set number of points your way and closed for little or nothing, with that number taken from your own trades. The long technical notes are gone from the hovers, and a few names are plainer, such as "More trades than the market's move was worth".

## 0.4.0 — 2026-10-27

- New: a Statistics page. Pick any dates, an instrument and an account, and see your results over that stretch: net P&L, win rate against your break-even, profit factor, expectancy in dollars and R, drawdown, an equity curve, a calendar of your days, and where your money came from by hour, side and instrument. At the bottom, from your measured history: what your history shows, the behaviours getting better and worse lately, and your early tell.
- New: Count P&L as Net or Gross, in Settings › Instruments beside your daily loss limit. Pick the one your prop firm uses for its daily drawdown. Your limit, your R, and every dollar alert and lock follow it. Net stays the default, so nothing changes unless you switch.
- Starting fresh is quieter. Until Keisaku has 10 of your sessions, it only speaks about money: your daily loss steps, giving back a good day, and a clearly bad losing run. Behaviour alerts switch on once it has enough of your history to judge them against. Settings › Alerts shows how many sessions it has so far.
- Giving back a good day is said once, and once more if you pass half of it, instead of again at every step down. With a give-back lock rule on, you get that rule's warning only, not two toasts for one thing.
- Locks react faster when you go flat or cancel your orders: Keisaku now reads both from Sierra's trade log as well as its position and order files, which can lag by up to a minute.
- Settings › Instruments: your daily loss limit, risk per trade, trades per session and Net/Gross sit on one row, with what each means behind its (i).

## 0.3.13 — 2026-10-26

- Fixed: on a PC where Windows Security (Smart App Control) blocks part of Keisaku, Settings stuck on "Loading your settings…" for ever. It now opens, and a banner says which file Windows refused and how to allow it. Restarting Keisaku from Settings also says so instead of claiming it worked.
- Fixed: "Max loss a day" and the "Daily loss limit" lock rule could end up as two different numbers, so the limit shown in the top bar and the alerts didn't match the lock. They are now one number: change either and the other follows, with your other dollar rules moving in step. If yours had drifted apart, Settings › Locks shows both and lets you pick one.
- Fixed: an old account that no longer trades could make most of your history read as empty, so Keisaku measured only a handful of sessions. Every day is read again.
- Fixed: switching between live and sim in Settings now re-measures on the side you switched to, and switching back keeps the account roles you had there.
- Fixed: Trading History could freeze at a percentage while measuring.
- The Accounts step tries again when counting your trading days fails, and lists every measured account instead of stopping at eight.
- Tape: trade clips come out as one clip per trade instead of one-minute pieces, finished trades are backed up during the session rather than only after the close, and the Tape no longer skips a minute where backed-up clips overlapped.
- The dashboard rebuilds a day that arrived before its market data, so its edge stats and Coach show up instead of staying blank.
- If two copies of Keisaku are installed on one PC, only the one that's running serves pages and syncs; the other stands by and says so.

## 0.3.12 — 2026-10-22

- An update now waits until Keisaku has finished measuring your history, instead of interrupting it part-way.

## 0.3.11 — 2026-10-22

- Fixed: if Keisaku was closed or updated while it was measuring your history, Trading History could stay stuck part-way (for example at 64%) and never measure again. It now says the measurement was interrupted, and you can measure again.

## 0.3.10 — 2026-10-22

- Your reports and your behavioural line now follow the "How far back" setting under Trading History, so sessions you left out no longer count.

## 0.3.9 — 2026-10-22

- Fixed: Settings refused to save once "Giving back winners" had been tuned on the Alerts step, so setup could not be finished and Keisaku could not be started. Saving works again.

## 0.3.8 — 2026-10-21

- **Choose which accounts your model learns from.** Settings › Accounts has
  three separate choices per account: its **Role** (what the locks judge),
  **Show** (whether it's on the dashboard) and **Measured** (whether its
  trades go into your alerts, tipping points, early tell, Coach and reports).
  An old account can stay measured while hidden, and a copy can be shown
  without being measured.
- **See what goes into your model.** A picture on the Accounts step shows how
  many trading days are measured, from which accounts, and what the dashboard
  and the locks use. The "How far back" slider sits right under it.
- **A copy never stands in for your main.** Each day is measured from the
  account you traded most, but on a day your main traded, a copy that
  happened to fill a trade more is no longer read in its place.
- **Old accounts tidied away.** Accounts that haven't traded in two weeks
  start hidden (their past days stay viewable) and are folded under "Older
  accounts". Tick several accounts to change their role, Show or Measured at
  once.
- **Clearer while frozen.** After a lock, Settings says on the page what is
  frozen and until when, instead of fading it, and once the lock is over the
  banner is a single line.
- **Behaviour tooltips**, a "Start from today" choice and a slider for how much
  of your history is measured.
- **Locks:** standing aside for a backup account works again, a daily-limit
  lock is no longer named after an earlier "Bad open" lock, and refusals say
  why and what to do.
- **The dashboard's "Updated" time** is outlined and flashes when it refreshes.

## 0.3.7 — 2026-10-21

- **The Coach explains why.** Where a pattern really shows in your own
  history, a Coach line can now carry a short note from two trading-psychology
  books (Tendler, Goldstein): why the pattern happens and one thing to try.
  You get it only when your own trades back it up, and at most once per topic
  in a session. A lock also suggests something to practise while you wait.
- **A focus for the month.** The Coach picks the one pattern that has cost
  you most lately and keeps it in front of you.
- **Shorter Coach cards.** Each line gives the fact and what to do. The
  evidence sits under "why?", and each card ends with one general tip.
- **The scorecard grades only the rows that apply to you.** How to read it
  now sits behind an (i) beside its title.
- **Reports open on one screen.** Every table is folded underneath it.
- **Lock suggestions for every kind of lock**, worked out from your own
  history. The give-back warning can now be set as three steps, each
  stronger than the last.
- **Tape survives a power cut.** A recording a power cut left unreadable is
  recovered the next time the recorder starts.
- **The tray icon:** "Exit Keisaku…" opens Settings, "Hide icon until
  sign-in" is offered while all is well, and two notifications tell you if
  Keisaku stops or your locks get paused.
- **Colours:** the Clarity palette's header icons are now indigo, and the
  Kanso palettes look less hazy.

## 0.3.6 — 2026-10-20

- **Your daily limit now locks you even if your last trade was a winner.**
  Past your daily limit, a green trade used to stop the lock from landing
  every time you went flat, so a session could stay live well past its
  limit. It now locks the first moment you are flat. If you have climbed
  back inside the limit by then, it still does not lock.
- **No more flashing "open orders" dialogs while you are in a trade.** When
  Sierra says you have working orders, Keisaku now waits for your position
  or orders to change, or a minute to pass, before it tries to lock again.
  It used to try every few seconds, and Sierra's warning popped up and
  disappeared each time.
- The session stats on the dashboard sit in a card of their own and fill
  the space beside the PnL chart, with bigger numbers.

## 0.3.5 — 2026-10-19

- **The Keisaku logo is where you can see it.** Settings opens with it on
  the Welcome page, and the installer now starts on a welcome page with the
  Keisaku icon and lettering (it used to open straight on the licence).
- The loading animation is redrawn from the logo: the stick, the candles
  falling and climbing, and the ink where it strikes.
- **Clarity is the default colour theme** for a new install, and it no
  longer uses gold: plain grey boxes with a dark accent, red only for
  losses and blue only for gains. Warnings keep an amber colour so they
  still stand out. If you already picked a theme, you keep it.
- **The dashboard has no more empty gaps.** Once you have traded, the
  lock rules no longer sit under the risk ring, so nothing gets pushed down
  the page (they are still in Settings › Locks and on the Locks chip at
  the top). The risk card lines up with the market panel beside it, and its
  score chart fills the room. The Coach runs the full width in two
  columns, so a long Coach shows everything without leaving a hole beside
  it.
- Before your first trade, your lock rules show as one compact card under
  the market panel.
- In dark mode, white text on coloured buttons and icons was hard or
  impossible to read in several themes. It is dark now wherever that reads
  better.
- The menu at the top is in a new order: Dashboard, Tape, Journal, Reports,
  Settings.
- In Settings › Your history, each finding about your trading is coloured
  by whether it is good or bad news, with its key figures picked out.
- The intro line on the Welcome page and the curve's "View as table" button
  are gone for now.
- Nothing about your alerts, locks or numbers changes.

## 0.3.4 — 2026-10-19

- **Pick your colours.** The button with three coloured dots, top right of
  every page, opens ten palettes: Classic, Clarity, Kanso Midori, Flexoki,
  Catppuccin, Kanagawa, Terminal Precision, Sumi & Vermilion (the new
  default), Kanso and Indigo Aizome. Each works in light or dark, and every
  page remembers your choice. In every palette a lock never looks like a
  loss.
- A new Keisaku logo and app icon.
- The dark status boxes you see when you hover the chips at the top, the
  chart readouts and the status panel in Settings now take on the palette
  you picked. They still read like a terminal, with gains and losses in the
  palette's own colours.
- The hover cards (the (i) beside a heading or a tile) carry a thin line of
  the palette's colour along the top.
- **The Tape is easier to scan.** Each trade row shows one behaviour badge
  judged against your own line, with the ladder, lock, alert and quick
  re-entry marks in their own columns. Filters are simpler. Each timeline is
  labelled and has a zoom box, and you can hover a trade on it for its card.
  The Journal uses the same trade rows.
- The player's header shows the trade the way its row does: number, side,
  contract, points, entry to exit, time, how long it was held and its
  behaviour badge.
- The keyboard shortcuts on the Tape open when you hover the **?**.
- Fixed: while you wrote a note on the Tape, the notes panel could stay on
  that trade after the tape had moved on to later ones. It now follows the
  trade on screen a few seconds after you stop typing.
- Nothing about your alerts, locks or numbers changes.

## 0.3.3 — 2026-10-18

- The status chips at the top of every page are easier to read in the light
  theme: darker text, and the time beside each one is no longer faded.
- Small tidy-ups behind the scenes. Nothing about your alerts, locks or
  numbers changes.

## 0.3.2 — 2026-10-17

- **Fixed: a trade that flipped straight from long to short (or back) was
  read wrong.** A single order that closed your position and opened the other
  way was counted as one trade instead of two, and two closes in the same
  instant could be matched to the wrong exits. Your trade count, points and
  the numbers your Coach and alerts compare you against now include those
  trades correctly.
- **Fixed: two orders filled in the same millisecond at the same price were
  counted once.** If you trade on two computers, that could make Keisaku
  refuse the other computer's copy of the day.
- **Fixed: the dashboard could show your session peak too low.** The Session
  Peak and Trough, the peak marker, each instrument's peak and the give-back
  figure now come from every trade you closed, not from 5-minute points. Your
  locks and alerts were never affected.
- Fixed: a session you traded only in the evening could be left out of your
  history.
- Fixed: in the evening, after the 6 pm ET reopen, the session already under
  way could be counted into your history before it was over.
- The win-rate alert only compares you with "your normal" once Keisaku has
  measured it from your own trades. Before that it just says how many of your
  recent closes made money.
- New users get "Normal" as the recommended alert level until Keisaku has
  seen 10 of your sessions; before that there isn't enough to tune it to you.
- Backup & sync warns you when Google Drive has set some of your backup files
  aside, and names which files and days are only on this computer.
- Tape: the notes drawer follows what is playing, J and K step from the
  playhead, and Merge ticks every trade already in the entry.
- Reports, Journal and Tape say what went wrong when something fails to load,
  instead of an empty page or "No trade logs found". The Journal fits a phone
  screen.
- Easier-to-read grey text in the light theme. Edge's Total R is labelled
  "gross".
- The dashboard rebuilds faster.

## 0.3.0 — 2026-10-15

- **New: Keisaku can see a winner you handed back.** A trade that ran well your
  way and was closed for little or nothing is now a warning sign of its own.
  Several of them in half an hour raise your risk ring and can headline an
  alert ("Giving winners back"), because what usually follows is trading
  faster. "Ran well" is measured from your own history: it is the top quarter
  of your own trades by how far they ran, not a fixed number of points.
- Your Coach can now tell you when handing winners back has cost you, judged
  on your own sessions, and stays quiet if it hasn't.
- Settings › Alerts has a new slider for it, "Giving back winners".
- After an update that changes what Keisaku measures, it now re-reads your
  history by itself at the first quiet moment: the market closed, or 30
  minutes flat with nothing working. You don't need to do anything. Your
  slider settings are kept.
- New: a Keisaku icon in the notification area next to the clock. It shows at
  a glance whether Keisaku is running and whether a lock is on.
- The dashboard now updates as soon as you save something in Settings.

## 0.2.7 — 2026-10-14

- Deleting today's trade logs is no longer a way out of a lock. Keisaku keeps
  its own copy of the day's logs as you trade, and with Backup & sync on, a
  copy in your sync folder too. If a log is deleted or cut short, the day is
  still read in full, and order entry is locked for the rest of the session
  under "History deleted".
- You can write in the Journal about a trade that is still open.
- A session's Tape minutes now count footage from every one of your computers.
- The dashboard refreshes faster and uses less of your computer.

## 0.2.6 — 2026-10-11

- **Fix:** the Tape now finishes each session properly. The installer had left
  out a small helper (ffprobe), so a recorded session was never joined, cut
  down to your trade clips or backed up. Nothing you recorded is lost; it is
  finished the next time Keisaku tidies up after the close.
- Record more than Sierra's main window. Settings › Tape › My screens lets you
  tick any mix of whole screens and Sierra's main window, e.g. two screens, or
  Sierra's window plus the screen with your detached charts. Each one is its
  own video, and on the Tape and in the Journal a Screen 1 | Screen 2 switch
  (or S) changes between them at the same moment.
- If the Tape is switched on but isn't recording, the bar and Settings › Tape
  now say so in red, with the reason.
- Tape recordings are on by default for new installs.
- Backup & sync can now include your Tape recordings (what you keep: your trade
  clips, or the whole sessions). Another computer pointed at the same folder
  can play them on its Tape and in its Journal.
- Finished reports are shared between your computers through Backup & sync.
- A day you traded the same account on two computers now shows the whole
  session on both, instead of half on each.
- Journal: trades you haven't written on are marked, a Written filter, rows on
  two lines, every tag shown, and the Result column shows pts and dollars at
  the same size.
- Merge trades into one journal entry straight from the Tape. Tick trades
  in the Highlights list and press Merge into one, as on the Journal page.
  Or, while watching (fullscreen too), press X on each re-entry and merge
  them from the notes panel, which also has a Merge… list of the trades
  either side of the one on screen.
- The top of the notes panel now always shows the trade you are writing on
  and its result, and which trades it is merged with, with Split and
  Unmerge all.

## 0.2.4 — 2026-10-08

- Keisaku now tells you when an account you haven't given a role starts
  trading. Until it has one, a lock still covers it, but it isn't judged
  against a daily loss limit and sends no alerts. You get one notification
  per session, a banner on the dashboard, and a "New" tag on the account in
  Settings › Accounts. If its trades match your main account's one for one,
  Keisaku says it looks like a copy. Pick a role and Save, or leave it on
  Other or Hide and Save, and the warning goes away.

## 0.2.3 — 2026-10-07

- Housekeeping: a page meant only for building Keisaku is no longer
  included in the install. Nothing you use changes.

## 0.2.2 — 2026-10-07

- Scrub the Tape and your trade clips with a sideways mouse wheel (or a
  left/right trackpad swipe): each notch is 5 seconds, right is forward.
  Past the end of a trade the video now keeps playing instead of stopping,
  so you can run straight on into what happened next.
- The Coach no longer stops working on sessions that reach its "going
  nowhere" line.
- New loading animations in Keisaku's own style while pages load.

## 0.2.1 — 2026-10-07

- A trade's clip in the Journal can be scrubbed again: clicking the bar
  under the video jumps there, and the playhead keeps moving. Before, the
  first click (or the clip reaching its first minute) froze the timeline.

## 0.2.0 — 2026-10-06

- **The journal, rebuilt.** Every trade opens as a page of properties, like
  a Notion page: pick from your lists or type a new choice, tick boxes, and
  write rich notes with headings, lists and checkboxes. Start from the
  Simple or Detailed set and change it to fit you (add a field, rename or
  recolour a choice), all from Journal properties (the gear).
- **Pictures in your notes.** Paste or drop a screenshot straight into a
  note. It's kept with your journal, and with your Backup & sync folder.
- **Notes beside the video.** On the Tape, and in a trade's clip (W), press
  N to write on the trade while it plays. It's the same note as on the
  Journal page, and it stays there in fullscreen.
- **Search your whole journal** for a word, a choice or a setup, across
  every session.
- Clips that span a recording break now play straight through, and menus
  open properly in fullscreen.
- A new install with no trades yet now says so on the Journal page instead
  of loading for ever.

## 0.1.16 — 2026-10-05

- **A trade journal.** The new Journal page lists every trade of a session
  so you can write on it: tags, setup, a rating, a note, or a detailed set
  of fields. Merge a re-entry into the trade it belongs to and give it a
  name. The same panel sits under the Tape's player, and the dashboard has
  one line to tag your last trade. Watch any trade's clip in a popup (W).
- **Backup & sync.** Settings → Your account → Backup & sync points Keisaku
  at one folder, for example in Google Drive. Your settings, lock rules,
  journal, records and trade history are kept there. A new computer pointed
  at it gets everything back, and a lock on one computer holds the same
  account on the other until it ends. Losses on one computer don't count
  toward the other's limits yet, only the locks they set.
- **Your alerts are tuned on your own recent days.** When Keisaku measures
  your history, it now checks its adjusted alert model against the one you
  started with on your most recent sessions, and keeps the adjusted one
  only if it warns on your bad days as early and isn't noisier. Settings →
  Your history says which one you're on and why.
- **Session risk has an Alert | Behaviour switch.** Alert is what your
  warnings fire on. Behaviour shows just your trading habits, with no P&L,
  split at your own line: where your sessions usually open.
- **The Tape plays the way you choose and stays that way.** Continuous plays
  on through the session, Back-to-back plays each run of trades, Per trade
  plays one at a time (M cycles). Fullscreen with F or a double-click. Trades
  your habits scored over your line are marked "Behaviour", with a filter.
- **Reports** compare each session or week with the previous one as well as
  your average.
- Settings no longer runs wider than a phone screen, and card headers are
  easier to read.

## 0.1.15 — 2026-10-02

- **"Too many trades too fast" is now one of your recommended locks.**
  Keisaku reads your own history for how many trades inside 5 minutes,
  while they are losing, start costing you the rest of the day, and sets
  the rule there. If your history doesn't show that yet, it starts at 7
  trades in 5 minutes and says so.
- **Recommended pattern locks only warn.** The losing streak, the busy half
  hour and the flurry rule start as warnings. If you want one to ask you,
  or put you in sim, change it in Settings → Locks.
- **Recommended numbers say where they come from.** When your history has
  no clear tipping point for a rule, its explanation now says the number is
  a starting point, not yours, so you know it's worth adjusting.

## 0.1.14 — 2026-10-02

- **You can see which lock is on and when it ends.** Settings → Locks now
  starts with whether you can trade. During a lock it says "You're locked
  out until 10:34 ET", with a countdown, the rule's name and what set it off.
  Once the lock is over it says "You can trade" and lists today's locks with
  their start and end times. Your own rules show under the names you gave them.
- **"Settings frozen" no longer looks like a lock.** After a lock, Settings
  stays frozen until the 17:00 ET close. That only means you can't edit your
  rules and limits. It is now a grey tile that says it is not a trading lock,
  so red always means you can't trade.
- **Hover the Locks chip in the top bar** to see the lock that is on, its rule
  and when it ends. After it ends, the chip shows the last lock and when it
  ended.

## 0.1.13 — 2026-10-02

- **A lock rule for a flurry of trades.** "Too many trades too fast" in
  Settings → Locks → Add a rule: pick how many trades, in how many minutes,
  and what happens when you get there while that stretch is losing. It can
  warn, ask, or put you in sim for a minute or more to reset. Before, the
  window was fixed at 30 minutes. A short, dense window (say 7 trades in 5
  minutes) catches a flurry while it is happening.
- **A flurry lock waits for you to be flat instead of giving up.** A lock
  can't start while you hold a position, and in a flurry you usually do.
  These rules used to treat that as done for the stretch. Now the lock
  starts the moment you're flat, as long as the stretch still qualifies.
- **The Locks view measures each trade-count rule in its own window.** A
  5-minute rule was being shown against your busiest half hour, so it looked
  close to firing when it wasn't.
- **The session pickers in Settings work again.** Choosing a session under
  "your session, replayed" (Locks, Alerts, Status) did nothing. It now
  replays the one you pick.

## 0.1.12 — 2026-10-01

- **Settings no longer says "Saved" when it didn't save.** On a day your
  settings are frozen (a lock fired, or you're down on the session), account
  roles and limits can't change until the 17:00 ET close. Before, you could
  still pick a new role and press Save. The page said "Saved", but the change
  was dropped and the old role came back. Now the Accounts step tells you it's
  frozen and why, and its controls are greyed out until the close. If you try
  to save a change the freeze blocks, Save tells you what wasn't saved.
- **The Coach's give-back line reads right once the day turns red.** After you
  had handed back more than everything you'd made, it printed "+-58". It now
  shows the real figure and tells you to flatten.
- **A Coach fault is shown, not hidden.** If the Coach hits an error, it says
  so instead of showing an empty panel that looks like a quiet session.

## 0.1.11 — 2026-10-01

- **MFE and MAE are right when you scale in and out.** The dollar figures on
  the MAE/MFE chart counted every contract you added during a trade as if you
  held all of them at its best and worst moments. A trade you added to and
  trimmed could show twice the run-up it really had. They now follow the
  position you actually held, tick by tick, including what you had already
  taken off. Trades held at one contract are unchanged.
- **Capture and the efficiency numbers are right on multi-contract trades.**
  They compared your whole position's result with a single contract's move,
  so a two-contract winner could read as more than 100% captured. Your capture
  may read a little lower than before; that is the corrected figure.
- **The chart's tooltip shows the most contracts you held at once** ("up to 2
  lots") rather than the total you added during the trade.
- **A lock that is due now lands the moment you are flat.** A lock never
  takes the platform while you hold a position, and it used to check only
  every ten seconds, so flipping straight from one trade into the next could
  slip past it for half an hour. It now watches for the first flat moment,
  however short, and locks then. If you open a position in the same instant
  the lock lands, the platform is handed straight back, so a lock can never
  trap you in a trade.

## 0.1.10 — 2026-10-01

- **Updates always replace the Keisaku you are running.** An automatic update
  could install into a different folder than the one Keisaku runs from, if
  Keisaku had ever been installed a second time somewhere else. When that
  happened your copy stayed on the old version and the page said "installing"
  forever. Updates now always go into Keisaku's own folder.
- **The dashboard always comes back after an install.** Installing a version
  by hand while an update was still pending used to leave the dashboard
  closed and the update marked as failed. Now the dashboard reopens and the
  new version is recorded.
- Also includes everything in 0.1.9 below, which was withdrawn before most
  copies received it:
- **Reports are written much faster.** After the first run, a report takes
  about a second instead of up to a few minutes, including while the market
  is open.
- **A session's report is finished after the close.** If a report was written
  while its session (or week) was still going, it now gets rewritten with the
  whole day once the session closes, and yesterday no longer shows
  "In progress".
- **"Update now" on Reports always does something.** If Keisaku was already
  writing other reports when you clicked it, the click used to be ignored. Now
  your report is written next.
- **One report that can't be written no longer holds up the rest.** Its row
  says "Couldn't write this report", every other report is still written, and
  Keisaku tries it again later. Before, the Reports page could say "writing…"
  forever.

## 0.1.9 — 2026-10-01 (withdrawn)

- **Reports are written much faster.** After the first run, a report takes
  about a second instead of up to a few minutes, including while the market
  is open.
- **A session's report is finished after the close.** If a report was written
  while its session (or week) was still going, it now gets rewritten with the
  whole day once the session closes, and yesterday no longer shows
  "In progress".
- **"Update now" on Reports always does something.** If Keisaku was already
  writing other reports when you clicked it, the click used to be ignored. Now
  your report is written next.
- **One report that can't be written no longer holds up the rest.** Its row
  says "Couldn't write this report", every other report is still written, and
  Keisaku tries it again later. Before, the Reports page could say "writing…"
  forever.

## 0.1.8 — 2026-09-30

- **The Environment panel's "The hour" box has its bar back.** Like the Range
  and Direction boxes beside it, it now shows a small bar with a line marking
  where the market counts as "boxed in", so you can see at a glance how close
  the last hour is to that line. It was missing on installed copies.

## 0.1.7 — 2026-09-30

- **The update button no longer says "The update did not start" when it did.**
  Clicking **Update** could show that message even though Keisaku went on to
  update itself. The button now keeps showing "Updating…" and the page comes
  back on the new version by itself. Because the button runs from the version
  you already have, you may see the old message one last time when you update
  to this version. If you do, wait a minute and reload the page.
- **Running the installer yourself no longer leaves the dashboard off.** After
  installing an update by hand, the dashboard comes back on its own. Before,
  it stayed off until you opened Keisaku from its icon.
- **The dashboard uses two columns in a narrower window**, so it reads better
  in a side pane of about 1000 pixels instead of as one long column.

## 0.1.6 — 2026-09-30

- **Keisaku is now installed as compiled code.** The program files in the
  Keisaku folder are no longer readable scripts. Nothing changes in how it
  works: the same dashboard, alerts, Coach, locks, Tape and reports, and every
  setting you've saved is kept.
- **Notifications have a new name inside Windows.** Keisaku now registers
  itself as "Keisaku". If you had turned Keisaku's notifications off or down in
  Windows Settings, check them once after this update. If you pinned Keisaku
  to the taskbar, pin it again from the Start menu.
- **Your early tell, week by week.** Trading History › Your early tell now
  draws how much worse the rest of your day went on the tell's side, as a
  rolling four weeks stepped each week, instead of one bar per calendar month.
  A single week holds too few sessions to split, so each bar covers four.
- **Clearer "lately" tags.** On your Coach and early tell, a tag getting better
  is green with an up arrow, getting worse is amber with a down arrow, and "lock
  may be hiding it" is purple. With too few recent sessions it says "too few
  lately to tell". The before and lately figures sit on separate rows, and only
  one hover card opens at a time.

## 0.1.5 — 2026-09-30

- **Updates reach you even if your PC is off after the close.** Before, a new
  version installed itself only while the market was closed. Now it can also
  install during the session, but only in a pause: you're flat, no orders are
  working, no lock is on, and you haven't traded for 30 minutes. It takes
  about a minute and keeps every setting.
- **New versions show up sooner.** Keisaku checks for them every hour, and the
  update pill finds out within 3 hours instead of 12.
- **The old "classic" dashboard is gone.** Its link has been removed, and its
  old address now opens your dashboard.

## 0.1.4 — 2026-09-30

- **Accounts from more brokers and prop firms.** Keisaku now recognises how each
  trading service in Sierra names its contracts: Rithmic (used by nearly every
  prop firm), Teton, CQG and Interactive Brokers. Before this, only Rithmic's
  names were read.
- **If Keisaku can't read an account's trades, it tells you.** Before, an
  account whose log it didn't understand just looked like a day with no
  trading, with no alerts and nothing for the lock to judge. Now Settings ›
  Accounts marks it in red, and the dashboard shows a warning.
- **"Check the log" button.** On that warning, it shows what Keisaku found in
  the log, ready to copy and send to the developer. It contains no account
  number and only a few sample prices.

## 0.1.3 — 2026-09-29

- **The Coach keeps up with how you trade now.** Your recent sessions count
  more when Keisaku decides what the Coach tells you. A habit you've fixed goes
  quiet, and a new one shows up sooner, without waiting months of history to
  confirm it. A pattern that has held all along keeps its line.
- **Keisaku doesn't take credit away from the lock.** When a pattern only looks
  better on days Keisaku stepped in and ended your session early, it isn't
  treated as fixed: the Coach keeps saying it.
- **Settings shows how each pattern has moved.** Your Coach and your tipping
  points carry a tag: *worse lately*, *improving lately*, *less lately* or
  *lock may be hiding it*. Hover it for the before and lately figures. Measure
  your history again to see them.
- **Your alerts and lock rules don't change.** When they fire is still judged
  on your whole history.

## 0.1.2 — 2026-09-29

- **Your limit and your risk are asked on Instruments now**, next to "Show
  results in". Trading History shows your results in R, so it needs to know
  what one R is first. Behaviour keeps the questions about what goes wrong.
- **No R figures before you've entered your risk.** Trading History used to
  show averages and best and worst days in R using a built-in guess of $60.
  Until you enter your own risk, it shows dollars. Check the "One unit of
  risk (R)" box on Instruments: if it says $60 and that isn't your risk,
  change it.

## 0.1.1 — 2026-09-29

- **Why "Measure again" is greyed out.** While Settings is frozen (a lock
  fired, or the session is down), Trading History now says so under the
  button, with the time it reopens. Nothing is missed: your history is measured
  again automatically after each weekday close, that day included.
- **Updates install themselves.** This is the first release delivered by
  Keisaku's own updater: the yellow pill, or on its own while the market is
  closed. It still finds an update when GitHub is limiting requests, and if
  GitHub can't be reached it says so rather than "no update".

## 0.1.0 — first beta

Keisaku learns from **your** trading, and from nobody else's.

- **Windows installer.** One `Keisaku-Setup-0.1.0.exe`, no Python needed, no
  admin rights. Unsigned for now: Windows shows "Windows protected your PC";
  choose More info, then Run anyway.
- **Beta license.** The installer asks you to accept it before installing, and
  a copy sits in the Keisaku folder as `LICENSE.txt`: your own use only, not
  financial advice, and no promise that the figures, alerts or lockout are
  always right.
- **Keisaku Settings, in order.** Connect Sierra Chart (or browse to your trade
  logs), pick your main and copier accounts and your main instrument, measure
  your history, and only then decide anything. On a first setup each step
  opens once the one before it is done. Open it again any time from the Start
  menu or the dashboard's **Settings** button.
- **Settings, redesigned.** A picture on Welcome of how Keisaku fits together,
  bigger and plainer descriptions, warnings you can't miss, and a tooltip on
  every row of the alert model. "Your history" is now **Trading History** and
  "About you" is **Behaviour**. Notifications live on the **Alerts** step,
  which recommends the minimum gap between alerts from your own sessions and
  shows the gap that will actually apply. The alert replay chart is easier to
  read.
- **Tape and Reports, in the same style as Settings.** One bar across every
  page, larger type, and dropdowns and tooltips that match. Settings shows
  "Saving…" over the page while it saves, and saves are quicker.
- **Are your alerts reaching you?** Settings → Alerts checks the three
  Windows switches that can hide one (notifications, Keisaku's own switch, Do
  not disturb), lets you allow Keisaku in one click, and checks again when
  you come back from Windows Settings.
- **A much deeper Coach.** Seven new things it checks your history for:
  opening into a dead market, a first hour that goes nowhere, trading with no
  direction and no range (right now, and as a share of your day), working a
  small range hard, cutting winners shorter as the day goes on, and trading on
  after a big loss. Each one speaks only if **your own** sessions show it costs
  you, in both halves of your history and beyond what chance produces, and it
  quotes your numbers. Every session also says how today's weekday ranks for
  you, and says plainly when that rank is not yet more than chance. Green lines
  now need proof too: a trade count is green only against your own tipping
  point, never just for being under your median.
- **A new dashboard**, in the same style as Settings, Tape and Reports. The
  market panel now reads as an answer: the verdict, what to do about it, then
  the three readings it came from, colour-coded, with every definition a hover
  away. Coach lines put what to DO right under the headline, in the line's
  colour. Your P&L line is blue above zero and red below. The behavioural risk
  chart is bigger, on a real time axis, with the alert bands drawn in. Hover
  anywhere on a figure's tile for what it means.
- **Behavioural risk, readable at a glance.** The ring shows where your own
  green and bad days peak, and once it cools off it still says how high
  today went. What's driving it is one line each, with the detail on hover.
- **Your early tell.** Keisaku checks a list of things you can know early in
  a session: how your first trades went, your first hour, a fast start,
  jumping back in after a loss, changing sides, sizing up, when you started,
  and how yesterday went. It checks each one against how the **rest** of your
  day went. If one of them has really predicted your days (in both halves of
  your history, and beyond what chance produces), the risk panel names it,
  for example "Your first trade · lost". It then shows how the rest of the
  day has gone on each side, and which side you're on today. If nothing has,
  it says so rather than guess. It works on a few trades a day, too. One
  reading is checked on its own first: how high your behavioural risk ran
  over your opening trades, chosen before looking at your history.
- **Your whole history, every account.** Measuring your history now reads
  every account in your logs, including ones you hide from the dashboard, so
  hiding an old account no longer shrinks what Keisaku learns from. After
  updating, open **Trading History** and measure again.
- **A suggested stop, from your own winners.** The market panel shows the
  stop that has kept about 9 of 10 of your winning trades alive at today's
  volatility, once you have enough winners on one market to measure it.
- **A clearer Coach.** On a green day it no longer counts down "room left"
  to your daily limit. When a day goes past several of your tipping points,
  the first is said in full and the rest are listed together on one line.
  Your session scorecard adds the two tape rows (trades in a dead market,
  trades with no direction and no range) once your own typical figure for
  them is measured.
- **Reports keep up with the day.** A report for a session or week that
  hasn't finished says **In progress** and has an **Update now** button. The
  list of reports refreshes itself when you open it, so today's session
  appears without a manual run, and **Show file** opens the report in
  Explorer.
- **First setup picks your main account for you.** On a first run, the
  account you traded most recently becomes your main account and the rest
  stay unselected. Change it on the Accounts step if that's wrong.
- **Light, dark, or follow Windows**, from the button at the right of the top
  bar. One choice holds on every Keisaku page.
- **The dashboard's chart** is titled instrument first: "MNQZ6 pts · net".
- **Edge panel, easier to read.** Heat, run and "the stop that keeps 90%"
  are in your instrument's points whatever units you picked, because that is
  how you place a stop; R is underneath. Max drawdown is in dollars. A new
  **Left per winner** tile sits beside Left on table: the total grows with
  how many winners you had, so a busy day looked worse than it was. The (i)
  by the panel's title says which instrument it covers and what 1R is.
- **Tape recordings you can find.** Each day's folder now holds just
  "Full tape 09.25-16.20 ET.mp4" and a **Trade clips** folder with files named
  by time, trade and result; the working files are hidden. Folder buttons on
  the Tape page open them in Explorer. If recording stops and starts (a
  restart, a shutdown), the pieces play as one session with the gap shown.
- **Keep my trades is the default.** Once a session is older than your keep
  days, Keisaku keeps a clip of every trade, alert and lock and deletes the
  full video. Switching from Keep everything leaves the sessions you already
  have whole; a **Cut them down to my trades** button on the Tape step does
  that when you choose to.
- **Simpler recording hours.** Cash session (09:25-16:20 ET) or full session
  (18:00-17:00 ET). Either way Keisaku records only while Sierra Chart is open.
- **The Tape pauses while a lock holds.** A minute after a lock takes the
  platform, recording stops, so the moment the lock spoke is still on the
  Tape. It starts again as soon as the lock lifts, whether the lock ran out or
  you turned it off. Sim mode you set yourself keeps recording.
- **Alert and Tape settings still save during a lock.** Your limits stay
  frozen for the rest of the session once a lock fires, but you can change
  alert and recording settings. Alert changes wait while a lock is holding,
  so saving one can never end a lock early.
- **Where your trading starts costing you.** Keisaku reads every session and
  shows the points after which your day has gone on to get worse (so many
  trades in half an hour, so many dollars down, so many losses in a row), each
  measured against your other sessions at the same time of day. You answer
  each one "That's me" or "Not really", plus your size, risk and plan.
- **Your Coach, tested on you.** Keisaku checks 37 common intraday problems
  against your own sessions: overtrading, flipping long and short, giving back
  a green day, losing runs, fast re-entries, trading a dead market, going up in
  size, a red first hour, the day after a red or a big day, your weakest
  weekday and half hours, how soon you get back in after a loss or a win,
  trades past your usual count, and more. Trading after a loss is not bad in
  itself: Keisaku only warns when YOUR history shows that getting back in
  within a certain time costs you, and then tells you how long to wait. The Coach speaks, live, only about the ones your
  history shows cost you: in both halves of it, and beyond what chance alone
  produces. Works at one or two trades a day as well as at a hundred.
  **Your history → Your Coach** lists every one, what it found, and a switch to
  silence any line.
- **Practising on Sierra's simulator.** If you trade Sim1 (or any sim
  account) rather than a live or evaluation account, Keisaku now reads your
  simulated trading: the same dashboard, alerts, Coach and report. Settings
  looks at your logs, recommends **Live** or **Sierra's simulator** on the
  Accounts step and tells you why; you confirm it. A `SIM` tag on every page
  keeps screenshots honest. Locks work on the simulator too: pick a second sim
  account as your **lock account** and a lock moves every chart there until it
  ends (trades placed there never count as your session). Settings shows how
  to add that account in Sierra and **checks that Sierra really lists it**
  before you move on. Chart Replay trades are left out of your days.
- **Accounts, explained where you choose.** An (i) beside **Role** says what
  each role actually changes, and one beside **Daily loss limit** says that a
  blank box uses the limit you set in the Behaviour step.
- **Results in R, $ or points.** Choose under **Instruments**. R (the
  default) reads the same on every instrument; the dashboard's edge panel and
  Settings both follow it. Each instrument is judged against its own R.
- **Alerts you can see before you choose.** Pick any of your sessions and see
  exactly when Keisaku would have spoken, with the recommended settings and
  with yours. One dial (Off, Less, Normal, More, A lot more) and a switch per
  warning sign. **Off** means no alert notifications at all.
- **Locks in plain words.** Ask whether to stop, a short forced break, your
  daily limit, a losing streak, trading too much, giving back a green day.
  Each has a **No**, a reason in your own numbers and how many of your sessions
  it would have fired on. Locks switch Sierra into simulation; turning them on
  takes a typed word, and Settings are frozen while a lock is on.
- **How firm a lock is, your choice.** **Easy**: turning Keisaku off ends a
  lock. **Firm**: it can't be turned off from Settings while a lock is on.
  **Strong**: even ending Keisaku in Task Manager doesn't help, because it comes
  straight back and the lock carries on. The way out of Strong is in the
  Settings page, and every lock ends at the 17:00 ET close.
- **Just track my days.** A lightweight setup with no history sync: the
  dashboard is your trading journal (trades, P&L, stats, Tape, reports), and
  the panels built on your history say what they need until you sync.
- **You choose how much history to read** (90 days, 180, a year, or all)
  before anything is synced, so years of logs can't stall the first run.
- **Every lock rule is its own rule** and can do any of the five things: warn,
  ask, sim for a few minutes, sim until a time, or end the day in sim. Add any
  kind with **+ Add**, remove any with the bin. Give-back can be dollars or a
  percentage, and only starts once a day is worth defending (at least 2R).
- **Trades in the session.** Your own plan for how many trades a day is enough:
  stack as many steps as you like, "5 trades: warn me", "10 trades: end the day
  in sim". A give-back rule may now take the platform too, if you choose.
- **One bar across every page** (Dashboard, Reports, Tape, Settings) showing
  Keisaku's live status wherever you are: running or not, locks on (green),
  off (amber) or LOCKED with the rule and a countdown, the alert level, the
  Tape, whether market data is arriving (green), stalled (amber) or the
  market is closed, and when the dashboard last updated. The bar also says
  where you are: the session you are looking at, or the Settings section. Hover any
  of them for the details, in a small terminal panel; click to change it.
- **Everything about locks in one place**, Settings → Locks: where Sierra
  stands right now, how far each account is from each rule, the padlock, and
  the rules themselves.
- **Updates install themselves.** When a new version is out, a yellow pill in
  the bottom-right corner installs it in one click. If you leave it, Keisaku
  installs it by itself once the market closes. It never updates while a lock
  is on or you're in a position, and it checks every download before running
  it. Your settings are kept. Turn the automatic part off in Settings → Status.
- **One Keisaku icon** in the Start menu, and on the desktop if you keep that
  box ticked. It opens Settings until setup is done, then your dashboard.
- **A Coach that knows you**: "past your tipping point", today against your
  usual (flips, re-entries, dead tape, scratches, capture), a hot opening,
  your weakest weekday, all in your own numbers. The scorecard scores every
  row, and the Environment panel shows its reading banner on NQ and ES.
- **Your dashboard, about you.** Coach lines, references, the Environment panel
  (NQ | ES) and every alert are measured on your own sessions. ES traders get
  the ES tape read on its own measured bands.
- **Reports.** Every session and week, written after the close, one click from
  the dashboard.
- **Keisaku Tape** (off until you turn it on): record Sierra Chart's window and
  watch every trade back as a clip. The files never leave your PC.
- **Your own commissions.** Every dollar figure is net of what you pay.
- **Status**, the last Settings step, is Keisaku's control panel: whether it is
  running, a switch each for alerts, locks and the Tape (locks still ask for
  their typed word), an edit shortcut beside each, and one **Turn Keisaku off**
  that stops everything, offered only while there is something to stop. Closing the windows doesn't
  stop Keisaku, and the page says so plainly. Saving only changes what you
  changed.
- **Running beside another Keisaku.** If one already runs on your PC, this copy
  can run beside it with its own tasks, and can never lock anything.
