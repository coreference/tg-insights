# Agent skill pack — Why Self-Control Seems (but May Not Be) Limited

`agent-kb/` is a ready-made skill (`kb-why-self-control-seems-limited`): `SKILL.md` = book profile + domain list, `domains/` = one routing table per domain, `references/` = one full knowledge file per topic.

It is regenerated automatically whenever the knowledge base changes, so a symlinked install never goes stale.

Install for Claude Code (symlink keeps it current):

Run in the library root (the folder holding `KNOWLEDGE_INDEX.md`):

```bash
mkdir -p ~/.claude/skills && ln -s "$PWD/sources/books/why-self-control-seems-limited/agent-kb" ~/.claude/skills/kb-why-self-control-seems-limited
```

or copy the folder into a project's `.claude/skills/kb-why-self-control-seems-limited/`. For claude.ai, zip the folder and upload it as a skill (re-upload after updates). For other agents, load `SKILL.md` as instructions and give file access to the folder.
