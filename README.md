<!-- readme-standard: 2026-11-02 -->
<img src="banner/banner.svg" alt="EntheoCommunity, the reading room, for visitors: threads grow from one point toward five others, in wine." width="100%">

# <img src="assets/icons/door-open.svg" width="32" height="32" alt=""> EntheoCommunity · the reading room, for visitors

*Only the pages an owner of this home has chosen to share.*

Set up by a member, and looked after by Christopher W ([@drasticstatic](https://github.com/drasticstatic)): nothing here speaks for Entheo Community, and the community decides what stays.

[![Open the reading room](https://img.shields.io/badge/open-the_reading_room-853943?style=flat-square)](https://entheocommunity.github.io/reading-room-public/)
![Kind](https://img.shields.io/badge/Kind-public_room-721212?style=flat-square)
![Changed](https://img.shields.io/badge/Changed-2026--12--15-384820?style=flat-square)
![For](https://img.shields.io/badge/For-visitors-64748b?style=flat-square)

<img src="assets/icons/map-pin.svg" width="16" height="16" alt=""> **You are here:** EntheoCommunity › `reading-room-public` · public, served by GitHub Pages from `main` · twin of `reading-room` (private): only the paths an owner lists arrive here

## <img src="assets/icons/compass.svg" width="24" height="24" alt=""> TL;DR

1. <img src="assets/icons/eye.svg" width="16" height="16" alt=""> **Read it at [entheocommunity.github.io/reading-room-public](https://entheocommunity.github.io/reading-room-public/).** The front page lists every page that has been shared here, and shows the door to the members' room.
2. <img src="assets/icons/circle-dashed.svg" width="16" height="16" alt=""> **Nothing has arrived yet** if this page and the front page are the only ones here. Nothing is listed, and nothing is waiting on anyone. EntheoCommunity is a home on GitHub set up for Entheo Community by a member. The community's own site is [entheo.community](https://www.entheo.community/).

## <img src="assets/icons/key-round.svg" width="24" height="24" alt=""> The members' room

Everything written for this home is read first in a private room,
[`EntheoCommunity/reading-room`](https://github.com/EntheoCommunity/reading-room), by its owners and the readers they name.
That link shows a 404 to anyone signed out or not yet invited: it means "not yet", not "broken". Access is the owner's
to give. Nobody here will ever ask for a password, a code or a key.

## <img src="assets/icons/shield-check.svg" width="24" height="24" alt=""> How this room works

```mermaid
flowchart LR
  R["EntheoCommunity/reading-room<br/>(private)"] -->|"only the paths an owner lists,<br/>after a tripwire that reads every file"| P["this repository<br/>(public, GitHub Pages)"]
  P --> V["visitors"]
  P -. "the door back" .-> R
```

When an owner decides a page is ready for visitors, they add it to the private room's list of pages to share, and an
automatic copy brings it here. The copy reads every file before it leaves (the words inside PDFs too; no keys, no agent
notes, nothing a machine or a person has not read). It records what it brought in `room-manifest.json`, which the
front page reads to list them.

| This repository holds | Written by |
| --- | --- |
| `index.html`, this `README.md`, `.nojekyll`, `banner/`, `assets/icons/`, `LICENSE`, `LICENSE-CONTENT` | the first commit, and after that by pull request; the automatic copy never touches them |
| every other page, and `room-manifest.json` | the automatic copy only; never edited here |

`assets/icons/` holds the icons the private room's own pages name, so a shared page never shows a missing one.

In its corner rests L.E.X.I., this home's helper, from the front site's own files at this same address (`/lexi/`, written by
`scripts/build-corner.mjs` in `entheocommunity.github.io`). Its colours are in the page's own style block. Nothing typed is
sent until Ask is pressed, and one thing is kept on the visitor's device: whether L.E.X.I. was left open.

The front page is plain HTML with no build step. It works on a phone, follows your light or dark setting, and is
served by GitHub Pages from `main`. `main` carries a deletion-only rule, because the automatic copy writes to it.

## <img src="assets/icons/git-pull-request.svg" width="24" height="24" alt=""> Suggest a change

A shared page is corrected in the private room it came from, and the next copy brings the correction here. For this
front page or this `README.md`, open an [issue](../../issues) or a pull request against `main`; a person with the role
merges it. Not on GitHub? One message to Christopher is enough.

<sub>EntheoCommunity on GitHub · [profile](https://github.com/EntheoCommunity) · code MIT, words CC BY-SA 4.0 (`LICENSE`, `LICENSE-CONTENT`); the name on the door and the mark belong to Entheo Community. Icons: Lucide (ISC), see <code>assets/icons/LICENSE</code>. Offered by a member, with the drasticstatic lab.</sub>
