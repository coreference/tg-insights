# Agent skill pack — Mind/Body Techniques for Asperger's Syndrome

`agent-kb/` is a ready-made skill (`kb-mind-body-techniques-for-aspergers`): `SKILL.md` = book profile + domain list, `domains/` = one routing table per domain, `references/` = one full knowledge file per topic.

It is regenerated automatically whenever the knowledge base changes, so a symlinked install never goes stale.

Install for Claude Code (symlink keeps it current):

Run in the library root (the folder holding `KNOWLEDGE_INDEX.md`):

```bash
mkdir -p ~/.claude/skills && ln -s "$PWD/sources/books/mind-body-techniques-for-aspergers/agent-kb" ~/.claude/skills/kb-mind-body-techniques-for-aspergers
```

or copy the folder into a project's `.claude/skills/kb-mind-body-techniques-for-aspergers/`. For claude.ai, zip the folder and upload it as a skill (re-upload after updates). For other agents, load `SKILL.md` as instructions and give file access to the folder.
