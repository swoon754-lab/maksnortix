# nortix-site

Landing page and release downloads for Nortix Talk+ — hosted with GitHub Pages at <https://maksnortix.bond>.

## Source code

All Nortix Talk clients and the relay server are open source under GPL-3.0-only:

- [nortix-talk-plus](https://github.com/swoon754-lab/nortix-talk-plus) — Android client (`com.mnm.plus`)
- [nortix-talk](https://github.com/swoon754-lab/nortix-talk) — Android client (`com.mnm.app`, Tor + Mesh)
- [nortix-talk-desktop](https://github.com/swoon754-lab/nortix-talk-desktop) — desktop client (Electron, Windows/Linux)
- [nortix-talk-server](https://github.com/swoon754-lab/nortix-talk-server) — relay server (Erlang/OTP 27+)

## Layout

- `index.html`, `site.js`, `img/` — landing page
- `downloads/`, `repo/`, `fdroid/`, `talkplus/`, `v2/` — APK, desktop builds and F-Droid repositories
- `nortix-signing-key.asc` — public GPG release-signing key
- `CNAME` — custom domain (`maksnortix.bond`)

Releases and signed artifacts: <https://github.com/swoon754-lab/maksnortix/releases>.
