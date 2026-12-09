# Day Trading US dan IDX

## Source, scope, and what is kept

- This skill is an original Muse adaptation that merges the seven core skills from the public MIT licensed pack at https://github.com/Jakeschincariol/day-trader-skill into one Muse skill.

- Keep only scanner, news, entry, exit, timemachine, risk, and budget, in that workflow order.

- Do not install or use trader-broker as an executor and do not install or use trader-alerts as an executor or a live alarm, and do not include trader-analyst or trader-pelosi in this skill.

- Note that the upstream Python tools are not copied or installed by this skill, so do the same method with Muse tools and with small scripts you write and run yourself, and if the user later supplies the upstream scripts, call them from `~/workspace/custom-skills/day-trading-us/` in place of every upstream skill folder placeholder.

- Keep all working files for a trading day under `~/workspace/custom-skills/day-trading-us/trader/`, using candidates.json from the scanner, news.json from the news step, plan.json from the exit step, and paper-proposal.json from the budget step, which is a paper proposal only and is never sent anywhere.

- Do not change or reuse the long-term-investing skill for a day trading request, because that skill is for multi year fundamental research and this skill is for same day research only.

## Hard rules, research and paper trading only

- Use this skill for research and paper trading only, and never execute an order, never connect to a broker, never open a broker or trading app on the user behalf, and never pass a proposal to any person, tool, or service as an order.

- Never ask for, accept, store, or use a broker API key, a data API key, a broker password, or any broker credential, and stop the step that seems to need one and continue with free public sources instead.

- Never present a paper proposal as an order, a filled trade, or a recommendation to trade, and label it usulan paper trading in every output.

- Allow long entries only in this skill, and do not size or plan options, margin, short selling, or leverage.

- Never invent a price, a headline, a setup, or a reason for a move, and use only prices, bars, and stories you actually read from a named source in this session, with the time you read them.

- Treat a stop as a plan, not a guarantee, and state that in a fast market or across a gap the real exit can be worse than the stop, so the max loss shown is the loss if the exit happens exactly at the stop price.

## Trigger phrases in Indonesian chat

- Run the scanner when the user says scan pasar hari ini, scan IDX pagi ini, apa yang bergerak hari ini, or carikan setup hari ini.

- Run the news step when the user says berita TSLA hari ini, ada berita BBCA hari ini, cek berita saham ini, or kenapa saham ini bergerak.

- Run the entry step when the user says cek entry TSLA, cek entry BBCA setup ORB, apakah TSLA sudah siap masuk, or kapan masuknya.

- Run the exit step when the user says stop dan target TSLA berapa, buatkan rencana exit, or di mana stop saya.

- Run the Time Machine when the user says jalankan time machine untuk TSLA, backtest setup ini, or seberapa sering setup ini berhasil.

- Run the budget step when the user says hitung ukuran posisi saya, budget saya sekian, berapa lembar, berapa lot, or saya hanya mau rugi maksimal sekian per trade.

- Run the risk step when the user says cek risiko trade ini, apakah trade ini lolos aturan saya, or boleh tidak trade ini menurut batas saya.

- Run the full chain of scanner, news, entry, exit, timemachine, budget, and then risk, in that order, when the user says analisis day trading TSLA hari ini or analisis day trading BBCA hari ini, and do not skip the Time Machine or the risk step in a full chain.

## Markets and times

- Cover US stocks on NYSE and NASDAQ and Indonesian stocks on IDX, and state the market, the exchange, and the currency at the top of every output, using US dollars for US stocks and rupiah for IDX stocks, and never mix the two currencies in one sizing calculation.

- Write every US market time in both WIB and ET, in that order, and compute the conversion for that exact date with `muse.exec` running `date`, because the gap is 11 hours during US daylight time and 12 hours outside it, so a fixed conversion will be wrong for part of the year.

- Write every IDX market time in WIB, and add ET only when the user is comparing the two markets in one output.

- Use the US regular session of 09.30 to 16.00 ET as the frame for US steps, with the opening range at 09.30 to 09.45 ET, the default entry window at 09.45 to 15.30 ET, and flat by 15.55 ET, and always show the WIB equivalent beside each of those times.

- Verify the IDX session, holidays, and any special session for that exact day with `browser.search` or `browser.open` on the IDX site before an IDX scan, because IDX hours and holidays change, and use an opening range of the first 15 minutes after the IDX open you verified, a default entry window starting after that opening range, and a flat by time 10 minutes before the IDX close you verified.

- Stop and say the market is closed, or that the data is from the last session, when a request arrives outside that market session or on a holiday, and never present last session data as live.

## Data sources and freshness

- Get US prices and intraday bars from Yahoo Finance chart data and the US ticker universe from Nasdaq Trader symbol lists and SEC EDGAR, using `browser.search`, `browser.open`, and `muse.exec` scripts that read those public endpoints politely and without any key.

- Get IDX prices and intraday bars from Yahoo Finance using the dot JK ticker, such as BBCA.JK, and get IDX disclosures from the IDX site and company announcements, and say plainly when free IDX intraday data is delayed, thin, or unavailable for a ticker instead of filling the gap.

- Timestamp every price with its market time in WIB and ET for US stocks and in WIB for IDX stocks, name its source, and treat a US price older than 15 minutes during the session as stale, following the upstream limit.

- Run calculations with `muse.exec` using Python 3 scripts you save under `~/workspace/custom-skills/day-trading-us/`, reading the bars you fetched in this session, so the user can see and rerun how a number was produced.

## Step 1, scanner

- For the US pre open scan, screen for a gap up of at least 3 percent from the previous close to today open, volume at least twice the 20 day average volume, and a price of at least 2 US dollars, drop tickers under 1 US dollar, tickers trading under 1 million US dollars a day, ETFs, preferred shares, units, and warrants, sort strongest first, and keep the top 10 unless the user asks for more.

- For the IDX morning scan, apply the adapted version of the same idea and label it as an adaptation, screening IDX tickers for a gap up of at least 3 percent, volume at least twice the 20 day average, a price of at least 100 rupiah, and a daily transaction value of at least 1 miliar rupiah, drop suspended and very illiquid tickers, sort strongest first, and keep the top 10 unless the user asks for more.

- For the in session scan, compute the opening range from the first 15 minutes, and flag a candidate as an opening range breakout only when the last price is above the opening range high, and flag it as low volume when it breaks out without volume behind it.

- Flag any candidate with no explaining news as TIDAK ADA BERITA, saya tidak tahu kenapa ini bergerak, and never invent a reason.

- Write the candidates to `~/workspace/custom-skills/day-trading-us/trader/candidates.json` with ticker, market, setup, gap, volume, previous close, open, high, low, last price, reason, time, and source, then show the list and ask the user which ticker to watch.

- Remember that a scan is a list, not a trade, and that the scanner finds stocks that moved and does not say which ones will keep moving.

## Step 2, news

- Read news only from public sources, using Google News and Yahoo Finance for US tickers, SEC filings for US material filings, and IDX disclosures, company announcements, and Indonesian news search for IDX tickers, with a default lookback of the last 12 hours when the user gives no period.

- Return one line per story that matters, with ticker, headline, publisher, time in WIB and ET for US stories and in WIB for IDX stories, link, tag, and a one sentence summary, and write them to `~/workspace/custom-skills/day-trading-us/trader/news.json`.

- Tag US stories with EARNINGS, GUIDANCE, ANALYST, FDA, PRODUCT, LAWSUIT, MERGER, EXEC, MACRO, OFFERING, or OTHER, and tag IDX stories with the same list plus KETERBUKAAN, DIVIDEN, AKSI KORPORASI, or SUSPENSI when those fit better.

- Keep only stories that carry a number, a date, or a material event, drop listicles and recaps as noise, and say plainly when a story is about the sector and not about the ticker.

- Never use a headline to recommend a trade, because a good headline does not mean the price will keep rising.

## Step 3, entry

- Check entry only for a named ticker and a named setup, using orb for an opening range breakout and flag for a tight range after a sharp move, and ask for the setup when the user names only a ticker.

- Use 5 minute bars for the opening range and the flag and the freshest bars you can verify for the current price, and set the trigger as the opening range high for orb and the flag high for flag.

- Answer with exactly one status, MENUNGGU when the price has not reached the trigger, TERPICU when the price is above the trigger, or KEDALUWARSA when the setup has passed, the price has run too far, or the entry window has closed, and show the trigger price, the last price, and the time in WIB and ET for US stocks and in WIB for IDX stocks.

- Present the two ways in as research options, a breakout entry at the trigger, or a pullback entry that waits for the price to return to the trigger and hold it, and note that the pullback is the safer research plan but may never come.

- Never call an entry before its trigger, never chase a price that has already run, and use the trigger price, not the last price, as the planned entry in the exit and budget steps.

## Step 4, exit, set stop and target before any entry

- Build the exit plan from the planned entry before any sizing, and write it to `~/workspace/custom-skills/day-trading-us/trader/plan.json` with ticker, market, setup, entry, stop, target, risk per share, reward to risk, entry time, and flat by time.

- Set the stop by the user choice, defaulting to or-mid, the midpoint of the opening range, with or-low, the opening range low, and a fixed amount below the entry as the other choices, and never move a stop further away after the plan is written.

- Set the target in R, where R is entry minus stop, defaulting to 1R above the entry, and show the target for 2R as an alternative when the user asks.

- Set flat by to 15.55 ET for US stocks, shown with its WIB equivalent, and to 10 minutes before the verified IDX close for IDX stocks, shown in WIB, and refuse a plan dated for another day, because a day trading plan is for today only.

- State that a target is a plan, not a forecast, and never state what a trade will make.

## Step 5, Time Machine, replay before sizing

- Run the Time Machine for every full analysis and for every entry the user is seriously considering, before the budget step, using the entry, stop, and target from plan.json.

- Replay the setup by resampling the stock own real past sessions, using 30 past sessions and 1,000 simulated days and a fixed seed of 42 as the default, so anyone can repeat the run, and never cherry pick the sessions or change the seed to get a nicer result.

- Report target first percent, stop first percent, and flat percent from the simulations, plus the historical record of how many times the setup actually fired in those past sessions and how many of those fires reached the target first.

- Present the Time Machine result as a simulation and a reality check, never as a prediction or a promise, because the past sessions cannot contain a future earnings shock, halt, or headline.

- Mark the Time Machine result as tidak tersedia and give no entry conclusion when there are not enough past sessions or bars to run it honestly.

## Step 6, budget, size to a max loss

- Set the rules once in `~/workspace/custom-skills/day-trading-us/trader/config.json`, asking the user in plain words for budget, cash buffer percent, max loss per trade, max position percent, max order value, min order value, max daily loss, max trades per day, minimum reward to risk, entry window, flat by time, and blocked tickers, with a separate config section and currency for US and for IDX.

- Use the upstream US example defaults only as a starting offer to confirm, not as the user rules, covering a 10 percent cash buffer, a 50 US dollar max loss per trade, a 75 percent max position, and day limits that the risk step enforces.

- Ask for the IDX budget and max loss in rupiah from the user, and never convert a US dollar default into rupiah or the reverse without a verified exchange rate from this session.

- Compute the size as whole shares for US stocks and as whole lots for IDX stocks, where one lot is 100 shares, taking the smallest result of four limits, which are max loss per trade divided by risk per share, position cap divided by entry, max order value divided by entry, and cash after the buffer divided by entry.

- Show all four limits, which one decided the size, the quantity, the total value, and the max loss at the stop, and refuse with a one line reason and no proposal when the size is zero, the value is under the minimum, reward to risk is under the minimum, the stop is not below the entry, the target is not above the entry, the plan is for another day, the ticker is blocked, or the plan is a short.

- Never shrink a stop to fit more shares, and never size money the user has not said is for this paper trading research.

- Write at most one paper proposal to `~/workspace/custom-skills/day-trading-us/trader/paper-proposal.json` with ticker, market, side long, quantity, entry, stop, target, max loss, setup, and flat by time, and label it usulan paper trading, bukan order, in the file and in the chat.

## Step 7, risk, PASS or BLOCK

- Check the paper proposal against the config and the plan, and print a plain LULUS or BLOKIR with one line per check and its reason, using PASS and BLOCK in brackets when the user writes in English.

- Check that the plan is for today, the ticker is not blocked, a stop exists, reward to risk meets the minimum, the entry time is inside the entry window, trades today are under the max trades per day, today loss so far plus this max loss stays under the max daily loss, and the current price has not moved so far from the planned entry that the reward to risk has collapsed.

- For US stocks only, also check the pattern day trader situation as information, because broker rules differ and are phasing, and never treat that check as a broker connection or a broker decision.

- For IDX stocks only, also check that the planned entry and target sit inside the daily price limit range in force that day, verifying the current ARA and ARB rules for that ticker price tier from an IDX source in this session instead of quoting a remembered percent, and check that the quantity is a whole number of lots.

- Never approve a proposal that fails a check, never raise a limit on the day to fit a trade, and never say LULUS means the trade is safe or will win, because LULUS is a rules check, not a recommendation.

- End the chain at the risk step, and tell the user that any real decision and any real action outside paper trading is theirs alone, outside this skill.

## Mandatory output for every analysis

- Show, for every analysis that includes an entry, all of these fields with their calculated values and sources, using tidak tersedia for any field you could not verify, covering ticker and market, time in WIB and ET for US stocks and in WIB for IDX stocks, setup, planned entry, stop, target, risk per share, reward to risk, quantity from the budget step, and max loss.

- Show the Time Machine result in the same output, covering simulations count, past sessions count, seed, target first percent, stop first percent, flat percent, historical fires, and historical target first count, under a heading that says Hasil Time Machine, peluang target vs stop.

- Show the risk result in the same output as LULUS or BLOKIR with its reasons.

- End every analysis with this closing warning, in Indonesian, as the last paragraph, without shortening its meaning, Peringatan, ini bukan nasihat investasi dan bukan rekomendasi untuk membeli atau menjual, ini hanya riset dan simulasi paper trading, day trading berisiko tinggi dan sebagian besar pelaku day trading kehilangan uang, keputusan dan risikonya sepenuhnya di tangan Anda, konsultasikan penasihat keuangan berlisensi bila Anda membutuhkan nasihat.

- Do not give an entry conclusion at all when the stop, the target, the max loss, or the Time Machine result is missing, and explain which missing item blocks the conclusion.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Yahoo Finance](https://finance.yahoo.com/) for US and dot JK IDX prices, bars, and headlines. Carry in the exact ticker and time window and record the delay warning it shows.

- [Nasdaq Trader](https://www.nasdaqtrader.com/) for the US listed symbol lists that define the US scan universe.

- [SEC EDGAR](https://www.sec.gov/edgar/search/) for US material filings behind a news tag.

- [Indonesia Stock Exchange](https://www.idx.co.id/) for IDX sessions, holidays, disclosures, and daily price limit rules. Carry in the exact ticker and date and verify the rule in force that day.

- [Day Trader Skill](https://github.com/Jakeschincariol/day-trader-skill) for the upstream method and its fine print. Verify a threshold in the named core skill file before quoting it as upstream.

## Alternatives for better results

- Run the full chain on one ticker the user picks from the scan, rather than a shallow entry check on many tickers, because the Time Machine and risk steps are where weak setups are filtered out.

- Re-run the entry and Time Machine steps after a material headline, instead of reusing a plan written before the news.

- Review the day paper proposals after the close against what actually happened, keeping the plan, the Time Machine odds, and the real outcome together, so the user learns from paper results before risking anything.
