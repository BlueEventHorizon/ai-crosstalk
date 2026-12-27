# ai-crosstalk

English | [日本語](README.ja.md)

This repository distributes `crosstalk`, a Claude Code plugin that sends a question or a notice to an AI (Claude Code / Codex) running in another session and brings the reply back.

---

## What It Does

| You want to                                                             | Skill                  |
| ----------------------------------------------------------------------- | ---------------------- |
| Ask or tell an AI running in another session something, and get a reply | `/crosstalk:crosstalk` |

The channel is chosen by the environment (herdr, Orca, otherwise Claude Code's Cross-session messaging). The recipient is found from plain words such as "the Codex in the other worktree".

**Every message is sent only after you approve it, one at a time, with the destination and the full text shown.** It never resends, nudges, or replies on the receiver's behalf.

**Use it when you want to:**

- ask an AI working in another worktree about the intent of a design
- tell an AI in another session that you have finished some work

See [`crosstalk/skills/crosstalk/README.md`](crosstalk/skills/crosstalk/README.md) for details (Japanese: [`README.ja.md`](crosstalk/skills/crosstalk/README.ja.md)).

---

## Installation

```bash
/plugin marketplace add BlueEventHorizon/ai-crosstalk
/plugin install crosstalk@ai-crosstalk
/reload-plugins
# Use: /crosstalk:crosstalk
```

On Claude Code v2.1.275+, a single command also works: `/plugin install crosstalk --marketplace BlueEventHorizon/ai-crosstalk` (Claude Code asks you to confirm before adding a new marketplace).

### Installation Scope

| Scope          | Applies to                     | Stored in                     | Shared via git  |
| -------------- | ------------------------------ | ----------------------------- | --------------- |
| user (default) | you, across all projects       | `~/.claude/settings.json`     | no              |
| project        | all collaborators on this repo | `.claude/settings.json`       | enablement only |
| local          | you, in this repo only         | `.claude/settings.local.json` | no              |

- `/plugin install` installs to the user scope by default, so the plugin is available in every project.
- To choose a scope: `claude plugin install crosstalk@ai-crosstalk --scope project` (`user` / `project` / `local`).
- The project scope shares only the enablement entry in `.claude/settings.json`. Each collaborator still runs the install command above once on their own machine.

---

## Repository Layout

```
.claude-plugin/marketplace.json          # marketplace catalog (lists crosstalk; source: ./crosstalk)
crosstalk/                               # plugin root
  .claude-plugin/plugin.json             # plugin manifest (namespace: "crosstalk")
  skills/
    crosstalk/
      SKILL.md                           # asks or tells another session's AI and presents the reply
      references/                        # per-channel details and the header format
      scripts/                           # crosstalk.py (channel detection, recipient resolution, sending, ...) and tests
docs/
  specs/crosstalk/                       # requirements, design, ADRs, and verification log
```

---

## Development

Run the tests:

```bash
cd crosstalk/skills/crosstalk/scripts
python3 -m unittest discover -s tests -t .
```

Validate the manifests:

```bash
claude plugin validate . --strict             # marketplace
claude plugin validate ./crosstalk --strict   # plugin
```

Load the plugin locally (without the marketplace):

```bash
claude --plugin-dir ./crosstalk
```

Acceptance check through the marketplace:

```bash
/plugin marketplace add ./
/plugin install crosstalk@ai-crosstalk
/reload-plugins
```

## License

MIT
