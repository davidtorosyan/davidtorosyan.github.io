# Project survey

Notes on which public repos belong on the portfolio, and where each one sits.
Surveyed 2026-10-26 from each repo's README, layout and main files; groove,
passport and kindle-cover-screensaver added 2026-12-14.

## On the site

| Group | Repo | What it is | Links |
|---|---|---|---|
| Web apps | groove | Personal music map: what you know, what you've barely explored, where to go next (Next.js, Supabase, MusicBrainz/ListenBrainz catalog). Invite-only; private repo, so no source link. | `/groove/` |
| Web apps | resonate | Singing coach: sing along to sheet music with per-note pitch and timing feedback, play the piano part; tuner, voice-range test. Signs in through Passport. | `/resonate/` |
| Web apps | lightsky | Choir practice files behind sign-in (PWA, Supabase auth via Passport, private file server). Single-user; private repo, so no source link. | `/lightsky/` |
| Web apps | passport | Shared sign-in and account approval for the apps on www.jimbo84.com (Supabase Auth, schema `passport`). Private repo, so no source link. | `/passport/` |
| Web apps (old) | hood | Zoomable jigsaw map for learning LA County neighborhoods: pieces connect only as true geographic neighbors; zoom regions → groups → neighborhoods. | `/hood/` |
| Web apps (old) | consciousness-map | Phone-first guide to theories of consciousness on the Landscape of Consciousness taxonomy: main quiz, per-category quizzes, adaptive mega quiz, share links, Russian. | `/consciousness-map/` |
| Web apps (old) | factorio-hub | Resource-planning site for Factorio (Nuxt, PrimeVue). | factoriohub.net |
| Web apps (old) | strooplang | Stroop-effect test in multiple languages (Vue 3, Vitest, Cypress). | `/strooplang/` |
| Libraries & tools | ti-js | TI-Basic interpreter/runtime for the browser, on npm. Links ti84-entertainment as "the old programs". | `/ti-js/` |
| Libraries & tools | urth | Converts the *Lexicon Urthus* into a Kindle dictionary. | source only |
| Libraries & tools | kindle-cover-screensaver | Rotating book-cover sleep screen for a jailbroken Kindle: Calibre → grayscale covers, a cron rotator, a KUAL extension. | source only |
| Just for fun | vanity | Vanity license-plate generator with CA DMV availability check. Lives in maximilian-reinsel/vanity (most commits are David's). | source only |
| Just for fun | wordle | Wordle solver bot. | source only |
| Just for fun | madness (+ madness-results) | March Madness bracket predictor. | source only |
| Just for fun | riddles | Jekyll site of puzzle write-ups. | `/riddles/` |
| Userscripts | letteropener | Love Letter card counting on Board Game Arena. | source only |
| Userscripts | command.games | Dominion randomizer for dominion.games. | source only |
| Userscripts | wikiwidth | "Toggle width" button for MediaWiki pages. | source only |
| Open source | ripgrep (fork) | Contributed `--ignore-file-case-insensitive` (ripgrep 11.0.0, commit 718a00f). | upstream commit |

Folded into other cards rather than listed: consciousness-theory-quiz (the
earlier version of consciousness-map, linked as "earlier quiz") and
ti84-entertainment (linked from ti-js).

## Left off

| Repo | Why |
|---|---|
| eggo | Owner's call: not for the portfolio. |
| KingdomCreator (fork, kingdomfork.com) | Owner's call: not for the portfolio. |
| BitwardenBackup | Personal backup utility. |
| telegram-drillbot | 2019 Telegram menu-bot library; dated. |
| wikimit (+ wikimit-hub) | Prototype; README says "Not ready yet". |
| btw | Personal Arch Linux install script. |
| bitwarden-clients, azure-devops-cli-extension, pegjs, keep-a-changelog, vanity (davidtorosyan/vanity) | Forks with no commits by David, or empty. |

## To check

- Demo URLs were not verified from the survey sandbox: `/resonate/`,
  `/strooplang/`, `/riddles/` and `/consciousness-theory-quiz/` in particular.
- ti-js and riddles READMEs link to davidtorosyan.com; the site is now
  www.jimbo84.com.
- resonate has no README; strooplang's README is Vite boilerplate.
