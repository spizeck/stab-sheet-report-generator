<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## Agent skills

Organizational and third-party agent skills are installed in
`.agents/skills/` via the `skills` CLI (open agentskills.io standard;
`skills-lock.json` pins exact versions). Codex and OpenCode discover
them natively; Claude Code follows the `.claude/skills/` symlinks.
Organizational doctrine is authored in `spizeck/app-foundations`
(`house`); do not hand-edit `.agents/skills/` copies — update with
`npx skills update`. See the agent-skills-distribution guide in the
app-foundations repository (docs/) for the full mechanism.
