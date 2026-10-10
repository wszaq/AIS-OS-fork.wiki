# Fork source guide

This repository is a fork of [the upstream project](https://github.com/nateherkai/AIS-OS).
The source snapshot for this guide is `ce9cb93a1145da5daba84ea37208ec35fd03606e` in `wszaq/AIS-OS-fork`.
The [GitHub repository](https://github.com/wszaq/AIS-OS-fork) identifies the upstream relationship.

## Attribution and scope

The snapshot contains six workflows and copies for Claude Code and Codex.
The README already covers first-time setup, the folder layout, and 3D Brain use.
Use the [existing entry page](https://github.com/wszaq/AIS-OS-fork/blob/ce9cb93a1145da5daba84ea37208ec35fd03606e/README.md#first-time-setup) instead of a second setup guide.
See [README.md](https://github.com/wszaq/AIS-OS-fork/blob/ce9cb93a1145da5daba84ea37208ec35fd03606e/README.md#L170-L174) and [README.md](https://github.com/wszaq/AIS-OS-fork/blob/ce9cb93a1145da5daba84ea37208ec35fd03606e/README.md#L117-L130).

## Compare before you merge

This guide does not claim which files differ from upstream. The review inspected this fork's source snapshot only.
Before you merge an upstream update, compare the relevant commit and files.
Keep existing attribution and asset notices with their sources.

## Skill maintenance

The canonical skills are in `.claude/skills`. `scripts/sync-codex-skills.sh` copies them into `.agents/skills`.
It transforms Markdown paths for Codex. It warns about orphan copies rather than deleting them.
See [scripts/sync-codex-skills.sh](https://github.com/wszaq/AIS-OS-fork/blob/ce9cb93a1145da5daba84ea37208ec35fd03606e/scripts/sync-codex-skills.sh#L1-L15) and [scripts/sync-codex-skills.sh](https://github.com/wszaq/AIS-OS-fork/blob/ce9cb93a1145da5daba84ea37208ec35fd03606e/scripts/sync-codex-skills.sh#L38-L58).
This source review did not run onboarding or change a personalized AI OS.
