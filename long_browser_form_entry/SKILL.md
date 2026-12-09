# Long Browser Form Entry

## Plan the batches

- Split a long entry task into small counted batches before you start, such as ten items per batch, and tell the user the batch size and the total count.

- Do one trial item first when the form is unfamiliar, then confirm the saved result with the user before you continue with the rest.

- Keep the source items in order and work through them in that order, so a later check can tell exactly which items are done and which are next.

## Report progress without restarting work

- Tell the user before a batch starts how many items it holds and roughly how long each item takes, using a measured pace from the items already done.

- Report progress in concrete counts in the main chat after each batch, such as how many items are saved and how many remain.

- Answer a user question about speed or progress in the main chat only, and do not send new instructions to the running browser worker while a batch is in progress.

- Treat a mid-task nudge as a question to answer, not as a new task, because sending fresh instructions to the browser worker forces it to re-read them and slows the work down.

- If the user asks you to stop, save what is already done first and report the last saved item before you stop.

## Save checkpoints and verify

- Save each item as soon as its fields are complete, and treat only a saved item as done.

- Record the last saved item after each batch, so a resume starts after that item and never re-enters an item that is already saved.

- After an interruption or a failed browser call, resume from the last saved item instead of restarting the batch from the beginning.

- Verify once at the end by counting the saved items against the source list, and report the final count and any items that still need attention.

## Work in the right browser tab

- Work in the in-app side-panel browser tab when the user has already opened the site there, because that tab is a browser tab you can work in without any extension.

- Ask for the browser extension only when the tab lives in the user personal Chrome outside the app.

- Do not tell the user the side-panel tab is inaccessible, and do not ask the user to log in again through a different route when the side-panel tab is already logged in.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a smaller first batch when the user is unsure the method will work, then expand the batch size once the pace is proven.

- Offer to stop at a checkpoint and resume later when the remaining work is long, instead of pushing through in one silent run.

- Ask the user to confirm any ambiguous source item before you enter it, rather than guessing and reworking it later.
