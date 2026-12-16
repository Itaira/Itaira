# github-profile

The profile README shown at the top of https://github.com/Itaira (the special repo `Itaira/Itaira`; GitHub only
shows it while that repo is **public**).

## Current state (2026-12-17)

- `README.md`: a short intro, then the nine featured projects in the order the owner chose: Moodle+, EngineeratioN,
  Algopal, Catch Finder, Ketzev (Trainer), Maple Flips, Recipes, TAR, Mr Sunday. One table row each: a thumbnail
  (`assets/<repo>.jpg`, 960×600) on the left, and a two-line pitch, the stack and the links on the right.
- Thumbnails live in this repo, not hot-linked from the project repos, so the card for a private repo (TAR) still shows a picture.
- Every featured repo has its own README with screenshots in `.github/readme/`. Where each set of screenshots
  came from is noted in that project's `docs/main.md` ("GitHub" section).

## Repo map (decided 2026-12-17)

| Repo | Visibility | Local folder |
|---|---|---|
| moodle-plus | featured (clean copy; working repo `moodle-plus-dev`, private) | `moodle-organizer/` |
| EngineeratioN | featured | `engineeration/` |
| algopal | featured (clean copy; working repo `algopal-dev`, private) | `auto-invest/` |
| catchfinder | featured | `catch-finder/` |
| ketzev | featured | `Trainer/` (GitHub `main` = `immersive-redesign`) |
| maple-flips | featured | `maple-flips/` |
| recipes | featured | `recipes/` |
| tar-telavivrental | featured, **code private** (real people's posts) | `tar-telavivrental/` |
| mr-sunday | featured | `indie-game/mr-sunday/` (local and GitHub `main` have diverged) |
| 3DPlanner, clausewise, auto-site-gen, tauy, ravivlaw, toolbox | private | |
| apartment-bot, tripmap, raviv-law-elevate, task-scribe-planner-ai, Nudge, resume-site, project | private + archived | |

## Before publishing (2026-12-17): what was removed

- **moodle-plus** and **algopal** on GitHub are cleaned public copies; the working repos are the private
  `moodle-plus-dev` and `algopal-dev`. Each project's own `docs/main.md` explains how its copy is made.
- **EngineeratioN** and **ketzev** histories were rewritten to remove personal details, and their author e-mail was set
  to the GitHub no-reply address.
- **tar-telavivrental** stays private (it holds other people's posts).
- The profile's Moodle+ thumbnail is the landing page (`assets/moodle-plus.jpg`).

## Writing rules for the READMEs

Professional and not AI-sounding (owner's request): plain sentences, concrete numbers taken from the project docs,
no hype words, no emoji, honest status lines. Every claim was checked against the code or docs before publishing.

## Pinning

GitHub has no API for profile pins. Pin by hand: profile → "Customize your pins" → the first six featured repos.
