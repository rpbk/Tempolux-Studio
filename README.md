# Tempolux Studio

![Tempolux Studio: generated paths, field structures and scene controls.](docs/screenshot.png)

An interactive visual workspace for generating paths from binary words and exploring
their relationships and fields. Part of [Tempolux](https://www.tempolux.life), by Rafał Borkowski.

## Run

The application is one file: **`Studio.html`**. Serve this folder over localhost
and open it in a modern WebGPU-capable browser. The current snapshot is
`Tempolux_Studio_1-3_worldspace (13).html`, whose internal title is Studio 1.3 RC.
Its source is preserved byte-for-byte; `snapshot/worldspace-13` marks that endpoint.

[Try the published programs](https://www.tempolux.life/?scene=CARTRIDGES&lang=en).

## Development history

[History and diffs of Studio.html](https://github.com/rpbk/Tempolux-Studio/commits/main/Studio.html)

The main history starts at `tempo nowe.html` and ends at the author-selected
worldspace (13) snapshot. Each distinct archived version changes the same file.
Identical copies are aliases, not extra edits. The separate Studio 3D variant is
kept on `variant/3d`; its branching point is provisional.

Documentation, benchmark reports, plans, calculators, video tools, standalone
machine demonstrators, a residual-image turtle experiment and an incomplete
generation stub were excluded from the simulator sequence. Their filenames and
classification reasons remain in `history.json`; original archives were not modified.

## Provenance

This history was reconstructed on 2026-11-26, not originally developed as Git commits.
Author dates use archival file modification times as proxies, not confirmed creation
dates. Committer dates record the real import. The sequence is a provisional reading
order, not verified historical parentage. Source filenames, SHA256 hashes, dates and
duplicate aliases are recorded in `history.json`, without private local source paths.
Every imported source was read back from Git and checked against its source hash.
This verifies archive integrity, not correctness of every historical application.

```sh
git log --format=fuller -- Studio.html
git log --all --graph --oneline
git diff <older-commit> <newer-commit> -- Studio.html
```

No license has been specified for this repository yet.
