# Data Analytics

## Source and scope of this adaptation

- This skill is an original Muse adaptation of the data analytics skill collection found in the public repo https://github.com/reason-machines/data-skills under skills/data-analytics-skills-claude, which itself points to https://github.com/nimrodfisher/data-analytics-skills as its source.

- Keep its structure of six categories, which are data quality and validation, documentation and knowledge, data analysis and investigation, data storytelling and visualization, stakeholder communication, and workflow optimization.

- Drop its Claude specific installation, cloning, and programmatic loading instructions, and do all work with Muse tools instead.

- Use this skill when the user asks for a data quality audit, exploratory analysis, cohort or segmentation analysis, a metric drop investigation, an A/B test analysis, SQL documentation, a dashboard specification, or an executive summary of findings.

## Never invent a number

- Never invent, estimate from memory, or copy an example number into a result, and treat every number in an upstream example, including simulated or random data, as an illustration only and never as a finding.

- Calculate every reported number from the file the user sent in this task, using a script or query you actually ran, and state the file name, sheet or table, rows used, rows excluded, and the formula or aggregation behind each main result.

- Stop and ask for the file, the correct sheet, or the meaning of a column when the data needed for a number is missing, unreadable, or ambiguous, and report that number as not calculated instead of guessing it.

- Show your calculation work by saving the analysis script under `~/workspace/` and naming it in the report, so the user can rerun it and get the same numbers.

- Cross check each headline number with a second calculation when practical, such as a row count check or a totals check, and report any mismatch instead of hiding it.

- Label every assumption, exclusion, and cleaning decision in an assumptions log inside the report, and separate observed results from interpretation and recommendation.

## Start with the file the user sent

- Read the supplied file with `muse.read` when it is a document or spreadsheet that tool can open, and inspect large or raw data files with `muse.exec` instead.

- Use `muse.exec` to run Python 3 with pandas and numpy from a script file you write under `~/workspace/`, reading CSV, Excel, or JSON from the exact path the user provided or uploaded, and never from a path you invented.

- Record the file profile before any analysis, covering file name, format, sheets or tables, row and column counts, column names and types, date range when a date column exists, and the count of missing and duplicate rows, all counted from the file itself.

- Ask only the essential context questions before you start, such as the business question, the metric definition, and the time period or segment that matters, and proceed with stated assumptions when the user does not answer.

## Audit data quality before analysis

- Run a data quality audit before analyzing unfamiliar data, checking missing values per column, duplicates, outliers and ranges, inconsistent labels or units, date gaps, and columns whose type does not match their content.

- Report each quality issue with its counted size from the file, such as the number and share of affected rows, and state whether you cleaned it, excluded it, or left it as is.

- Never silently drop rows, fill missing values, or change units, and apply a cleaning step only after you state it and, when it changes results materially, after the user agrees.

- Validate any SQL the user supplies or that you write by checking its tables, joins, filters, grouping, and date logic against the file or schema the user provided, and document it in business terms with its assumptions and edge cases.

## Run the analysis by pattern

- For exploratory analysis, describe distributions, patterns, and outliers from the calculated profile, then suggest the next analysis that the data can actually support.

- For a metric investigation, define the metric and its baseline from the file, build a hypothesis list, then test each hypothesis by segment and by time using calculated values, and rank the likely causes by the size of their calculated contribution.

- For cohort, segmentation, funnel, or time series work, state the cohort definition, the grouping rule, and the denominator for every rate before you present it.

- For an A/B test, validate group sizes from the file, check for sample ratio mismatch, calculate significance and confidence intervals with a named test, and report practical significance separately from statistical significance.

- For a dashboard specification, deliver metric definitions with formulas, the data source for each metric, filters, refresh needs, and success criteria, without presenting example values as real data.

- Chain steps for complex work in this order, analysis planning, data quality audit, the main analysis, assumptions log, documentation, and executive summary, and finish each step before moving to the next.

## Visualize and report

- Build a chart only from calculated values, choose the chart type that matches the comparison, and label axes, units, period, and sample size on every chart.

- Use the documents or artifact tools to deliver a report or spreadsheet when the user wants a file, and keep the underlying calculated table with the report so numbers can be traced back to rows.

- Write the executive summary from the calculated findings only, leading with the answer, then the evidence, then the limitation, and keep speculation out of the summary.

- Run a final QA checklist before sharing, covering that every number traces to a script output, definitions are consistent throughout, assumptions are logged, and charts match their tables.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Data Skills collection](https://github.com/reason-machines/data-skills) for the collection this adaptation came from. Verify the exact skill name and source repo in its index before relying on a detail.

- [Data Analytics Skills source](https://github.com/nimrodfisher/data-analytics-skills) for the upstream category structure and individual skill list. Use it as method reference only, and never as a source of numbers for a user analysis.

## Alternatives for better results

- Ask for the raw file instead of a screenshot or a pasted summary when numbers matter, because only the raw file can be recalculated and audited.

- Start with a profile and quality audit on a single sheet or table when a workbook is large, then expand after the user confirms the right source.

- Deliver the calculated table alongside the narrative when a result will be reused, so the user can check or update it without rerunning the whole analysis.
