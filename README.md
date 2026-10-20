# LingoBlend Dictionaries

Download the companion dictionary for a LingoBlend blended book, so looking a word up shows the word it replaced.

A [LingoBlend](https://www.lingoblend.app) plugin for
[CrossPoint Reader](https://github.com/crosspoint-reader/crosspoint-reader),
listed in Plugin Hub's Community Plugins.

On the reader: **Home → Plugins → Plugin Hub → Community Plugins →
LingoBlend Dictionaries → Install**. Setup, and installing by USB instead:
[lingoblend.app/crosspoint](https://www.lingoblend.app/crosspoint).

The installed files are in [`lingoblend-dict.crosspoint-plugin/`](lingoblend-dict.crosspoint-plugin/);
its README describes the plugin.

## Maintainers

This repository is generated. The source lives in the LingoBlend monorepo
(`crosspoint-plugin/lingoblend-dict/`) and is published with
`node crosspoint-plugin/build.mjs --hub-repos <dir>`, so edits made here are
overwritten. Every change ships as a new `version` in both `manifest.json`
and `device.json` and a new GitHub Release tagged `v<version>`. A published
tag is never moved or reused: Plugin Hub installs from it.
