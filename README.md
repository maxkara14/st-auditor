<div align="center">

# 🔎 ST Auditor

**Review SillyTavern extensions before you ship**

**English** · [Русский](README.ru.md) · [Sample report](examples/quick.md) · [Copy the prompt](prompts/audit.en.md) · [MIT](LICENSE)

</div>

What happens if a player switches chats during a request? Can a deleted reply trigger another scan? ST Auditor guides your coding agent through the source and reproducible checks. Each finding pairs evidence with a suggested fix and a regression check.

**14 stages · 7 modes · 13 sections in a full report**

## Try it without installing

Copy the entire [standalone prompt](prompts/audit.en.md) and supply the extension files, mode and target SillyTavern version. Remove credentials and private chats first. Without a runtime, an assistant can only review the supplied material.

## Install the skill

Download this repository. Copy the folder as **st-auditor** into your agent’s skills directory. Rename st-auditor-main if needed. Keep SKILL.md and references together. Start a fresh session in your extension workspace.

| Client | User folder | Example |
|---|---|---|
| [Codex](https://developers.openai.com/codex/skills/) | ~/.agents/skills/st-auditor/ | `$st-auditor full ./my-extension` |
| [Claude Code](https://code.claude.com/docs/en/skills) | ~/.claude/skills/st-auditor/ | `/st-auditor quick ./my-extension` |
| [Cursor](https://cursor.com/docs/context/skills) | ~/.cursor/skills/st-auditor/ | Ask Cursor to use ST Auditor |

Other [Agent Skills](https://agentskills.io/specification) clients can use their own skills directory. No installation inside SillyTavern, bundled executable or separate API key is required. Model usage may cost money.

## Choose a mode

| Mode | Question |
|---|---|
| **full** (default) | What needs fixing before release? |
| quick | Where can the main workflow break? |
| security | Where do chat data and secrets go? |
| performance | What slows down in long chats? |
| compatibility | Does the code match this ST revision? |
| ui | Is it usable on mobile and with a keyboard? |
| regression | Which earlier issues still reproduce? |

> Use ST Auditor in regression mode on ./my-extension. Compare against AUDIT_REPORT.md and verify the cancellation fix.

Existing reports are preserved. Ask for chat-only output to skip file creation. Instructions alone cannot enforce isolation. Check agent permissions and use disposable environments for unfamiliar code.

[Checklist](references/checklist.md) · [Report format](references/report.md) · Independent community project
