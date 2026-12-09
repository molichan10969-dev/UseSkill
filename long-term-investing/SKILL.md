# Long-Term Investing

## Sources and purpose

- This skill combines three public sources into one Muse workflow, covering long term investing from https://github.com/tradermonty/claude-trading-skills, technical analysis from https://github.com/staskh/trading_skills, and data analytics from https://github.com/reason-machines/data-skills, whose Muse adaptation already lives at `~/workspace/custom-skills/data-analytics/SKILL.md`.

- Take the fundamental, moat, DCF, margin of safety, and dividend method mainly from the upstream us-stock-analysis skill, and take screening discipline from its value-dividend-screener and kanchi-dividend-sop skills, without copying their scripts or API setup.

- Take the technical indicators and their thresholds from the upstream technical-analysis skill, which uses RSI, MACD, Bollinger Bands, SMA, EMA, ATR, and ADX computed from price history.

- Add support and resistance and entry timing as an explicit Muse extension at the user request, because the upstream technical skill does not name support and resistance, and calculate those levels from the same verified price history instead of inventing them.

- Use this skill for research on one stock or a small watchlist, for a portfolio review of holdings the user names, and for comparing two or more stocks on the same basis.

## Analysis and research only

- Use this skill for analysis and research only, and never execute a real money order, connect a broker account for trading, place or cancel an order, or pass an order instruction to any other tool, skill, or person.

- Present every output as research with a disclaimer that it is not financial advice and not a promise of return, and that the final decision and its risk stay with the user.

- Never require a paid data API key, a broker login, or an Interactive Brokers or Alpaca connection, and continue with public sources and files the user sends when those are unavailable.

- Do not store any API key, broker credential, or account number in a skill file, a script, or a report.

## Markets, tickers, and data sources

- Cover Indonesia Stock Exchange stocks and US stocks, and state the exchange, currency, and ticker format at the top of every report.

- Write an IDX ticker with its exchange context, such as BBCA.JK in data tools and BBCA on IDX in the report, and use rupiah values with their unit, such as miliar or triliun rupiah, exactly as the source states them.

- Write a US ticker as traded, such as AAPL on NASDAQ, and use US dollar values with their unit from the source filing.

- Prefer primary sources, using IDX disclosures and audited company financial statements and investor relations material for IDX stocks, and SEC EDGAR filings such as 10-K and 10-Q plus investor relations material for US stocks.

- Use `browser.search` with the finance vertical and `browser.open` on the primary source or a reputable finance page to find and verify current price, financial statements, and dividend history, and record the source name, period, and date for every data block.

- Use files the user sends, such as a financial statement PDF, a spreadsheet, or a price history CSV, as a primary input, reading them with `muse.read` and calculating from them with `muse.exec`.

## Step 3 first in practice, verify every number with data analytics

- Apply the data analytics rule before, during, and after the other two steps, even though it is listed as Step 3 in the combined workflow, because no fundamental or technical conclusion may rest on an unverified number.

- Never invent a number, and calculate every reported figure from a financial statement, a filing, a price history file, or a named live source you actually opened in this session.

- Show the formula and inputs behind every calculated ratio, growth rate, DCF value, yield, and technical indicator, and name the script you ran when a script produced it.

- Save analysis scripts under `~/workspace/` and run them with `muse.exec` using Python 3 with pandas and numpy, reading the exact file or data table recorded in the report, so the user can rerun them and get the same result.

- Stop that part of the analysis and mark its result as not calculated when the needed statement, period, or price history is missing or inconsistent, and never fill the gap with a remembered figure, an example figure, or a figure from a different period.

- Cross check a headline figure against a second source or a totals check when practical, and report a mismatch with both values and their sources instead of choosing one silently.

- Log every assumption, exclusion, currency conversion, and share count choice in an assumptions section, and separate verified facts, calculations, interpretation, and recommendation in the report.

## Step 1, long term investing, fundamentals, moat, DCF, margin of safety, and dividends

- Start with a business snapshot covering what the company sells, how it makes money, its sector, its main competitors, and the one sentence investment thesis you will test.

- Analyze the income statement, balance sheet, and cash flow statement over at least three years and preferably five, covering revenue and EPS growth, gross, operating, and net margins, cash, debt, and equity, and operating cash flow and free cash flow, with free cash flow defined as operating cash flow minus capital expenditure.

- Calculate and interpret profitability, liquidity, solvency, and efficiency ratios, using ROE and ROIC for quality, current ratio and quick ratio for liquidity, debt to equity and interest coverage for solvency, and flag high debt, negative or falling free cash flow, shrinking margins, falling revenue, and share dilution as red flags.

- Assess the moat in words and evidence, covering brand, network effects, switching costs, cost advantage, regulation, and patents, and support the judgement with calculated ROE or ROIC persistence, pricing power, and market share information from a named source rather than a slogan.

- Check valuation multiples against the company own five year history and its sector when that data is verified, covering price to earnings, forward price to earnings, price to book, price to sales, PEG, and EV to EBITDA, and for dividend stocks also calculate the Graham style PER multiplied by PBR figure used in the upstream dividend method.

- Build a DCF valuation only from verified free cash flow, projecting free cash flow for five to ten years with an explicit growth assumption, discounting at an explicit WACC or discount rate you state and justify, adding a terminal value with its method stated, and dividing by a verified diluted share count to get intrinsic value per share.

- Run a DCF sensitivity check that varies growth and discount rate, and report a bear, base, and bull intrinsic value instead of a single fragile point estimate.

- Calculate margin of safety as intrinsic value minus current price, divided by intrinsic value, expressed as a percent, and treat a thin or negative margin of safety as a reason to wait even when the business is good.

- Analyze dividends only from verified history, covering current yield calculated as annual dividend per share divided by current price, payout ratio on earnings and on free cash flow, dividend growth over three and five years, years of uninterrupted payment, and any cut or suspension, and treat a payout above a sustainable level or a recent cut as a warning.

- Score Step 1 in the report as Pass, Watch, or Fail for each of business quality and moat, financial health, growth, valuation and margin of safety, and dividends when relevant, with the calculated evidence for each score.

## Step 2, technical analysis, trend, support and resistance, and entry timing

- Use daily price history as the default for a long term investor, with at least one year when available and never fewer bars than an indicator needs to warm up, and state the period, the number of bars, the source, and whether prices are adjusted.

- Calculate indicators from that price history with `muse.exec`, following the upstream set of RSI, MACD, Bollinger Bands, SMA, EMA, ATR, and ADX, and include SMA 20, SMA 50, and SMA 200 and EMA 9 and EMA 21 when the history is long enough.

- Judge trend first, covering price versus SMA 50 and SMA 200, SMA 20 above SMA 50 as a golden cross style signal, ADX above 25 as a strong trend, and MACD and EMA 9 and 21 crossovers with a crossover zero to five bars ago treated as fresh.

- Apply the upstream interpretation thresholds, covering RSI above 70 as overbought and below 30 as oversold, price near a Bollinger Band as a possible reversal area, and annualized volatility and ATR as risk context rather than a buy signal.

- Calculate support and resistance from the verified price history, using recent swing lows and swing highs, the 52 week low and high, and price zones where the stock repeatedly turned, and report each level as a calculated price with the dates or swings that produced it.

- Propose an entry price zone, not a single magic price, anchored to the lower of the DCF price that gives the required margin of safety and a technical area such as support, a pullback to a moving average, or a pullback from the 52 week high, and state the condition that would confirm the entry, such as a fresh bullish crossover or RSI recovering from oversold.

- Suggest staged entry in tranches when risk is high, following the upstream dividend method pattern of splitting a planned position across a first entry and lower follow up levels, and label the amounts as a planning illustration in percent of the planned position, never as an order.

- Score Step 2 in the report as Uptrend, Sideways, or Downtrend, plus Overbought, Neutral, or Oversold, with the calculated indicator values behind the score.

## Combine the steps into one decision

- Give a decision of BELI only when Step 1 passes on quality and financial health, the base case margin of safety is at least 20 percent, Step 3 verification is complete for the figures used, and Step 2 is not overbought and not in a confirmed downtrend.

- Give a decision of TAHAN when the user already holds the stock, the business still passes Step 1, but price is fairly valued with a margin of safety below 20 percent, or Step 2 is overbought, so adding is not attractive while the thesis is intact.

- Give a decision of JANGAN BELI when the business is good but the margin of safety is negative or the stock is severely overbought, or when verification is incomplete, or when Step 2 shows a downtrend with no support or reversal evidence yet, and state what price or evidence would change the decision.

- Give a decision of JUAL only as a research view on a holding the user names, when the thesis breaks, such as a dividend cut or suspension, payout rising to an unsustainable level, deteriorating fundamentals across periods, a broken moat, or extreme overvaluation, and separate a trim suggestion from a full exit suggestion.

- Downgrade any decision by one level when a key figure could not be verified, and write the missing figure explicitly in the reason column.

- State the risk for every decision, covering the main business risk, the valuation risk if the growth assumption fails, the technical risk level such as the support whose break would invalidate the entry idea, and the currency and market risk that applies to IDX or US holdings.

## Final output, one decision table plus its evidence

- Deliver the final result as one decision table with exactly these columns in this order, Ticker, Harga Terakhir dan Tanggal, Nilai Intrinsik DCF Base, Margin of Safety, Fundamental, Teknikal, Harga Entry yang Disarankan, Keputusan, Alasan, and Risiko.

- Use only BELI, TAHAN, JANGAN BELI, or JUAL in the Keputusan column, one per stock, and keep each table cell short so the table stays readable in chat.

- Follow the table with a short evidence section per stock that the table cannot hold, covering the Step 1 scores, the DCF assumptions and sensitivity range, the dividend check, the Step 2 indicator values and support and resistance levels, and the Step 3 verification note with sources and periods.

- End every report with the assumptions log, a data freshness note stating when each price and statement was taken, and the research only disclaimer.

- Present the report in Indonesian when the user writes in Indonesian, keeping ratio names, indicator names, and ticker symbols in their standard English form.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Indonesia Stock Exchange](https://www.idx.co.id/) for IDX listed company disclosures, financial statements, and corporate actions. Carry in the exact ticker and reporting period and verify figures in the filing itself.

- [SEC EDGAR](https://www.sec.gov/edgar/search/) for US company filings such as 10-K and 10-Q. Carry in the company name or ticker and the filing period.

- [Claude Trading Skills](https://github.com/tradermonty/claude-trading-skills) for the upstream long term, value dividend, and dividend portfolio methods. Verify thresholds in the named skill file before quoting them.

- [Trading Skills](https://github.com/staskh/trading_skills) for the upstream technical analysis skill and its indicator thresholds. Verify the indicator list in its technical-analysis skill file.

## Alternatives for better results

- Analyze one stock deeply before a watchlist, because DCF and moat work done properly on one name is worth more than a shallow table on many names.

- Ask the user for their holding price and holding period when they own the stock, so TAHAN and JUAL reasoning can be framed on their position without inventing a cost basis.

- Re-run the same workflow after a new quarterly or annual report is published, and show what changed versus the previous report instead of starting the thesis from zero.
