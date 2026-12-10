# Actualyzer for Obsidian (beta releases)

This repository holds the **beta releases** of the Actualyzer plugin for
Obsidian. The plugin syncs a folder of ecology notes (people, settings, ties)
with Actualyzer, both ways, on desktop and mobile.

The source code, tests and decisions live in the Actualyzer repository
(`connectors/obsidian`). Releases here are built and published by that
repository's CI. Do not commit code here.

## Install the beta with BRAT

1. In Obsidian, install the community plugin **BRAT** (Beta Reviewers Auto-update Tool).
2. Run the command **BRAT: Add a beta plugin for testing**.
3. Enter `Integral-Productivity/actualyzer-obsidian` and confirm.
4. Turn on **Actualyzer** under Settings, Community plugins.
5. Run **Actualyzer: Sign in**, then **Actualyzer: Unlock**, then **Actualyzer: Sync**.

Needs Obsidian 1.11.4 or later.

## What the plugin promises

- When an item changed in both Obsidian and Actualyzer, it shows both versions
  and changes nothing until you pick one for every item.
- It never overwrites a note that you edit during a sync, and it never deletes a note.
- Your notes are encrypted on your device before they reach Actualyzer.
- Your session, and your key if you choose "Keep unlocked on this device",
  stay in Obsidian's secret storage, never in your vault.

## What is in a release

Each release is tagged with the plugin version (for example `0.1.0`, no "v")
and holds `main.js`, `manifest.json` and `styles.css`. The `manifest.json` at
the root of this repository always matches the latest release.
