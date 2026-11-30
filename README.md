# Canvas & Press updates

## Download

**[Latest release](https://github.com/Volatile-Apps/canvas-and-press-updates/releases/latest)**:
macOS (12 or later, Apple silicon and Intel), Windows (10 or 11, 64-bit)
and Linux (64-bit, GTK 3). The release page explains how to open the app
the first time.

Windows and Linux builds are made by the *Build installers* workflow here
(started by hand; see the app's `docs/RELEASING.md`).

## About this repository

This repository publishes updates for copies of Canvas & Press downloaded
directly (not from an app store).

- `feed.json` (served by GitHub Pages) tells the app about the newest
  version. It is signed; the app ignores a feed that isn't signed with the
  release key built into it.
- Installers are attached to this repository's Releases.

Nothing here is meant to be edited by hand except through the release
process described in the app's `docs/RELEASING.md`.
