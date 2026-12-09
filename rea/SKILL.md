# REA — Reverse Engineer Anything

## Source and scope of this adaptation

- This skill is an original Muse adaptation of the REA investigation method from the public MIT licensed project at https://github.com/morluto/rea, whose upstream skill is named reverse-engineer-anything.

- Keep the upstream method, which is route the target first, work summary first, and finish with evidence and unknowns, and drop its Claude Code, Codex, and Cursor specific setup and plugin instructions.

- Use this skill when a claim depends on a shipped binary or package, decompilation, requested runtime evidence, or a comparison with behavior that available source code does not establish.

- Skip REA for ordinary analysis of a complete source repository, and use `muse.read`, `muse.exec`, and normal repository tools instead.

- Ask which target the user means when they say only my app, with no name, file, URL, or already selected target.

## Confirm authorization before any analysis

- Analyze only a target the user owns, a target that is public, or a target the user has explicit permission to analyze, and record which of those three bases applies before you start.

- Stop and ask for proof or clarification of permission when the basis is unclear, and do not proceed while it stays unclear.

- Work only on files the user uploads, files already under `~/workspace/`, or public URLs the user supplies, and refer to targets only with those workspace paths or URLs.

- Never write or run a command that accesses a local Windows drive directly, and ask the user to upload the file or place it in the workspace when they mention a local drive path.

- Do not use REA for unauthorized access, bypassing licensing or DRM or other protections, copyright infringement, malware creation or deployment, spying or surveillance, or exploiting a vulnerability, following the upstream disclaimer.

- Do not download, install, or run a target binary, package, or setup tool without the user approving that specific action first, and show the plan and its source before any install.

## Connect only when needed

- Treat installing this skill as instructions only, because it does not register an MCP server, install an analysis engine, or add tools to Muse.

- Check first whether a REA connector is already available with `muse.connector_search`, and use its actual tool list and schemas when it is connected.

- Check a local REA CLI only when a task needs it, with `muse.exec` running `rea --help` or `rea list --json` from a trusted folder under `~/workspace/` that is outside the target project.

- Do not run diagnostics or setup before every investigation when REA tools are already available and working.

- When REA tools are absent or a provider is unavailable, diagnose the observed blocker, continue with the supported work in the next section, and tell the user exactly what is missing.

- Set up a REA MCP connection only with the user approval for that setup, using [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), and never with a client flag for another agent product.

- Remember that REA setup does not install its prerequisites, such as Node.js, Java, Ghidra, IDA, Hopper, Kuna, JADX, Binwalk, or Unblob, and report a missing prerequisite instead of installing it silently.

## Route the target first

- Route a JavaScript, Electron, or ASAR target to JavaScript analysis first, using `muse.read` for extracted files in the workspace and, when approved and available, `muse.exec` running `npx -y rea-agents@latest analyze-javascript-application ~/workspace/<target> --json`, then read its modules, imports, Electron boundaries, evidence, and unknowns.

- Route a website or web app target to `browser.browse` for live interaction on a user owned or public page, and to `browser.open` and `browser.search` for reading public pages, and keep passive traffic review within the page origin plus any API origin the user authorizes.

- Route a native binary, library, or analysis database to summary inspection first, using `muse.exec` with read only local tools that are already installed, such as `file`, `sha256sum`, `strings`, `readelf`, `objdump`, or `otool` equivalents, and use a connected REA provider such as Ghidra, IDA, Hopper, or Kuna only when it is available and the user approves deep decompilation.

- Route an Android APK, a managed or .NET assembly, a packaged app or archive, and a firmware image to the matching summary inspection for that format first, using `muse.exec` read only tools and any connected REA inspection tool for that format, and extract an archive only into a new folder under `~/workspace/` that the user selects.

- Route runtime or network evidence, such as a HAR, SAZ, pcap, or recorded capture the user supplies in the workspace, to inspection of that recording only, and do not treat registrations or declarations in a file as observed traffic.

- Route a request to rebuild a feature from findings to an explanation first, covering what would change and why, and start building only when the user asks for the build.

## Work summary first

- Start every investigation with the summary view and its inline evidence or graph, and widen to a complete record only when the task needs that detail to travel with the answer.

- Keep each claim small and checkable, and record its evidence before you widen the scope.

- Keep a finding ledger that links each conclusion to its evidence reference, confidence, evidence type, tool used, target name and SHA-256 digest when available, and procedure or function address when relevant.

- Distinguish observations, inferences, and unknowns in every report, and never present an inference as an observation.

- Treat a missing table, section, or API as an observed absence only after you checked that named place, and state that limits or paging do not prove completeness.

- Do not infer behavior from a declared architecture or file type alone, and do not infer trust from a signature, because a signature shows identity and integrity only.

## Plan broader investigations

- Inspect the current target identity, session state, and retained evidence before planning a multi feature or multi subsystem investigation.

- Split a broad investigation into stages, work one stage at a time, and keep residual unknowns and the required follow up explicit at each stage.

- Reuse retained evidence references when you compare functions, versions, or modules, instead of repeating an identical inspection call.

- Save an evidence bundle or a written ledger under `~/workspace/` when an investigation will continue in a later session, so its references can be restored.

## Finish the task

- Explain findings in plain language tied to the returned evidence, in Indonesian when the user writes in Indonesian.

- State your confidence, what you did not observe, and what you did not check, and list unknowns and limitations instead of filling gaps by guessing.

- Close or stop any analysis process you started when its engine is no longer needed, and note anything left running.

- Offer the useful next step the findings support, such as a deeper decompile of one named function, a version comparison, or a reconstruction plan, and wait for the user choice before starting it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [REA on GitHub](https://github.com/morluto/rea) for the upstream project, its documentation links, and its disclaimer. Carry in the exact target type and question, and verify version specific claims in the repo itself.

- [REA website](https://rea.tools/) for its worked guides and showcases. Verify any guide step against the current GitHub documentation before you rely on it.

## Alternatives for better results

- Start with the summary inspection and public or uploaded evidence when deep providers are unavailable, and report what that level can and cannot establish instead of blocking the whole task.

- Ask the user to upload a smaller sample, a single module, or a capture file when the full target is too large to inspect reliably in one pass.

- Compare two supplied versions side by side with the same checks, so differences come from the targets and not from a changed method.
