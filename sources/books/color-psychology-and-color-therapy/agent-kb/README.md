# Agent skill pack — Color Psychology and Color Therapy: A Factual Study of the Influence of Color on Human Life

`agent-kb/` is a ready-made skill (`kb-color-psychology-and-color-therapy`): `SKILL.md` = book profile + domain list, `domains/` = one routing table per domain, `references/` = one full knowledge file per topic.

It is regenerated automatically whenever the knowledge base changes, so a symlinked install never goes stale.

Install for Claude Code (symlink keeps it current):

Run in the library root (the folder holding `KNOWLEDGE_INDEX.md`):

```bash
mkdir -p ~/.claude/skills && ln -s "$PWD/sources/books/color-psychology-and-color-therapy/agent-kb" ~/.claude/skills/kb-color-psychology-and-color-therapy
```

or copy the folder into a project's `.claude/skills/kb-color-psychology-and-color-therapy/`. For claude.ai, zip the folder and upload it as a skill (re-upload after updates). For other agents, load `SKILL.md` as instructions and give file access to the folder.
