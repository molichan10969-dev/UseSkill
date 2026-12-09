# PRD

## Start from the idea

- Start in the spirit of Ngoding Pake AI with one question, Mau bikin apa hari ini, and take the user idea in plain language as the input.

- Accept a short idea as a valid start, then expand it yourself instead of making the user fill a long form first.

- Ask at most three clarifying questions, and only when the answer would change the MVP scope, the target user, or the platform.

- State your assumptions openly in the PRD when you proceed without an answer, and list them again under Risiko, Asumsi, dan Pertanyaan Terbuka.

## Choose the template and agent

- Offer a template choice that matches the public templates on ngodingpakeai.com, and default sensibly when the user does not choose.

- Use Starter Next JS with Next.js, Node.js, PostgreSQL, and Docker as the default for a fullstack web app.

- Use Starter Mobile with Expo, Express, PostgreSQL, Drizzle ORM, and Better Auth when the idea is an Android and iOS app.

- Use Starter TanStack with TanStack Start, Node.js, PostgreSQL, and Docker, or Starter Monorepo with Express API, TanStack Start, Tailwind CSS, Better Auth, and Drizzle ORM, when the user prefers that stack or the project needs a separate API.

- Use the SaaS pattern with TanStack Start, PostgreSQL, Node.js, Docker, and Mayar when the idea needs subscriptions or online payment in Indonesia.

- Ask which coding agent the user will use when it matters for the prompt format, choosing from Claude Code, Codex, Cursor, Gemini CLI, Antigravity, Windsurf, GitHub Copilot, OpenCode, or Lainnya, and default to a generic prompt that works in any of them.

## Write the PRD in the fixed output order

- Produce the output as one Markdown document that follows [the output template](references/output-template.md) in exact order, without skipping a section.

- Write the sections as Ringkasan Ide, Latar Belakang dan Masalah, Tujuan dan Metrik Sukses, Target Pengguna dan Persona, Ruang Lingkup MVP, Fitur Utama, User Stories, Alur Pengguna, Daftar Halaman dan Layar, Model Data, API, Tech Stack dan Arsitektur, Kebutuhan Non Fungsional, Roadmap, Task untuk AI Coding, Prompt Pertama, and Risiko, Asumsi, dan Pertanyaan Terbuka.

- Keep the MVP tight, and move nice to have ideas into Di luar MVP or Nanti instead of inflating the first release.

- Give every main feature an ID, a priority of P0, P1, or P2, a description, business rules, and testable acceptance criteria written as a checklist.

- Write user stories in the form Sebagai peran, saya ingin aksi, supaya manfaat, and cover each P0 feature with at least one story.

- Specify the data model with table names, fields, types, and relations, and specify each API endpoint with method, path, auth, request, and response.

- Name real pages and screens with their purpose, main elements, and main action, so a design or coding agent can build them without guessing.

## Break the PRD into tasks for AI coding

- Break the work into small ordered tasks after the PRD sections, grouped by Fase 0 Setup, Fase 1 MVP inti, Fase 2 Pelengkap, and Fase 3 Rilis dan uji.

- Give every task an ID such as TASK-01, a title, its phase, the PRD context it implements, step by step instructions, the files to create or change, and a checklist for done.

- End every task with a Prompt siap salin in its own code block, written as a complete instruction the user can paste into their coding agent without editing it first.

- Make each prompt self contained by including the relevant feature, data fields, page elements, and acceptance criteria inside the prompt itself, because the coding agent may not read the whole PRD.

- Order tasks by dependency, so setup, auth, and data model come before features that use them, and a user can work through them in order.

- Add one Prompt Pertama at the end for starting the project from the chosen template or an empty folder, covering install, database setup, and running the app locally.

## Present and deliver the result

- Present the result in Indonesian when the user writes in Indonesian, with technical terms kept in English where that is clearer, matching the language style of the source site.

- Deliver a short summary in chat with the app name, MVP scope, stack, and task count, plus the full PRD as a Markdown document the user can download or copy.

- Offer the next step after delivery, such as trimming the MVP, adding a feature, or generating the prompt for the first task only, and do not start coding the app unless the user asks for that.

- Note honestly when a detail is your standard PRD practice rather than something copied from the site, because the site generation flow sits behind a Google sign in and its exact PRD headings are not public.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Ngoding Pake AI](https://www.ngodingpakeai.com/) for the source flow this skill mirrors, turning an idea into a plan and tasks for AI coding, with template choices on its templates page. Carry in the user idea and template choice, and verify any public claim on the site itself because generation requires sign in.

## Alternatives for better results

- Ask for an existing codebase or a screenshot or document when the user already has an app, and write the PRD as a feature plan on top of that app instead of a new project.

- Produce a one page mini PRD first when the idea is still vague, then expand it into the full template after the user confirms the MVP scope.

- Split a very large idea into a first PRD for the MVP and a separate list of follow up PRDs, rather than one oversized document.
