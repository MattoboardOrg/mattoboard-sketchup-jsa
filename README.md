# MattoBoard — SketchUp for iPad (beta)

Manifests for installing the MattoBoard extension in the SketchUp for iPad
TestFlight beta, which loads extensions from GitHub URLs.

The extension panel itself is hosted by MattoBoard; this repository holds only
the `manifest.json` files SketchUp reads, plus a small self-contained
diagnostic page.

## Install

In SketchUp for iPad: menu → **Extensions → Manage Extensions** → **+** tab,
then paste one of:

- Everything at once (both extensions):
  `https://github.com/MattoboardOrg/mattoboard-sketchup-jsa`
- Just the MattoBoard panel:
  `https://github.com/MattoboardOrg/mattoboard-sketchup-jsa/tree/main/mattoboard`
- Just the frame-check probe:
  `https://github.com/MattoboardOrg/mattoboard-sketchup-jsa/tree/main/frame-check`

SketchUp re-reads a pasted URL when the first model of each app launch opens;
paste it again to pick up manifest changes sooner. Panel code updates do not
need a re-paste — the panel is served from MattoBoard's servers.

## Contents

- `mattoboard/` — the MattoBoard panel (sidebar window). Currently points at a
  preview build; not the production extension.
- `frame-check/` — a diagnostic page that reports the webview's origin facts
  (referrer, ancestor origins, storage availability) and embeds the hosted
  panel to verify it is allowed to load. Used to debug installs; harmless to
  run.

This is a temporary beta distribution channel, maintained from the MattoBoard
monorepo (`apps/sketchup_extension/jsa_spike/ipad/`).
