<p align="center"><a href="https://discord.gg/QvqzkB95G4"><img src="https://discord.com/api/guilds/1344851225538986064/widget.png?style=banner3" alt="Discord Banner 3"/></a></p>

***


| Channel | Status |
| --- | --- |
| Release | [![Release](https://github.com/PlayTazUO/TazUOactions/workflows/build-test.yml/badge.svg?branch=main)](https://github.com/PlayTazUO/TazUOactions/workflows/build-test.yml) |
| Dev | [![Dev](https://github.com/PlayTazUO/TazUOactions/workflows/build-test.yml/badge.svg?branch=dev)](https://github.com/PlayTazUO/TazUOactions/workflows/build-test.yml) |


# What is TazUO?
**TazUO** was originally a fork from ClassicUO with the mindset of adding features requested by users to improve QOL. **TazUO** has since moved away from ClassicUO, we will keep an eye on ClassicUO updates and incorporate changes or fixes as they have a wider user base that provides bug reports, but **TazUO** will no longer be merging all changes from ClassicUO.

# Play now
The easiest way to play with TazUO is via our [launcher](https://github.com/bittiez/TUO-Launcher/releases/latest)!

# TazUO features
Check out our [wiki](../../wiki) for details on all the changes TazUO has made for players!

# Working on this website

This site is built with [Astro](https://astro.build) and [Starlight](https://starlight.astro.build).

```bash
npm install     # first time only
npm run dev     # live dev server with hot reload at http://localhost:4321
npm run build   # production build into ./dist
npm run preview # serve the built site locally
```

Edits to content (`src/content/docs/`), components (`src/components/`) and styles
(`src/styles/`) reload in the browser automatically while `npm run dev` is running.
The colour palette lives in `src/styles/theme.css`.

The "Active Development" card pulls live commit stats from the GitHub API **at build
time** (see `src/components/CommitStats.astro`). Builds need network access; if the
API is rate-limited the component degrades to just a link to the commit history.
Set `GITHUB_TOKEN` in your build environment to raise the rate limit.
  