# Factorio mods

Each folder here is a Factorio mod with its own git repo. This file has the instructions that are
the same for all of them. Each mod's own `AGENTS.md` has only what is specific to that mod, and wins
where the two differ.

## Rules

1. **`experimental` is always ahead of or equal to `main`, never behind.** Work happens on
   `experimental`. To release, fast-forward `main` to it. If `main` ever gets a commit that
   `experimental` lacks, fast-forward `experimental` to `main` right away.
2. **Only two remote branches: `experimental` and `main`.** Don't push any other branch to origin.
   Delete any other remote branch that turns up, such as a `claude/...` branch.
3. **Only change the version for a release.** Leave the version in `info.json` and in the changelog
   headers alone until a release, and ask the owner before changing it.
4. **`changelog.txt` follows [Factorio's changelog format](https://lua-api.factorio.com/latest/auxiliary/changelog-format.html).**
   A line of 99 dashes, then `Version: X.Y.Z` and `Date: YYYY-MM-DD`. Category lines are indented
   2 spaces and end with `:` (e.g. `Features:`, `Changes:`, `Bugfixes:`, `Balancing:`,
   `Graphics:`). Entries are indented 4 spaces and start with `- `, and continuation lines are
   indented 6 spaces. Use spaces only, with no trailing whitespace and the newest version on top.
5. **List Claude as a co-author on every commit it writes.** End the message with a
   `Co-Authored-By: Claude ... <noreply@anthropic.com>` trailer.
6. **Write in simple, plain English.** Many players are not native English speakers. This covers
   in-game strings, help, docs, the changelog, the README and commit messages. Use short
   sentences and common words, write like a person would, and avoid typical AI phrasing.
7. **Make one cohesive commit per feature or fix.** Fold follow-up tweaks, review fixes and
   changes of direction into that commit (amend it, or squash before pushing) instead of adding
   small commits like "drop the hint line". This also covers bugs you find in a new feature before
   it is released: the fixes go into the feature's commit, not into commits of their own. Before
   pushing, look at the commits since `origin/experimental` and squash any that belong together.
8. **Test all code thoroughly, so that nothing that worked before breaks.** When you fix a bug, add
   a test that fails without the fix, so the bug can't come back.
9. **Keep downloaded tools in this `factorio-mods` folder, and out of git.** This covers every tool
   you need to download, headless Factorio too. Put them in `factorio-mods/tools/`, outside the
   mods' own repos, and never commit them.
10. **Work locally.** Do all work in the repos on the owner's computer. Don't build or change things
    in a cloud environment of your own, or in a cloud copy of a repo. The tests that GitHub Actions
    runs on every push are fine.
11. **`factorio-mods` only points to commits on a mod's `main`.** Never commit a submodule pointer to a
    commit that is only on `experimental`. While you work on `experimental`, `git status` here shows
    the mod as modified. That is normal, so leave it. Update the pointer after a release, when `main`
    has the commit.

## Writing for players

Write like a mod author explaining the mod to another player.

### Words and sentences

- Use Factorio's words and the exact names of buttons, settings and other controls.
- Give each thing one name and stick to it across the mod, README and changelog. Repeating a
  word is fine. Don't switch to a synonym just for variety.
- Prefer common words like "use", "choose", "change", "get" and "show" when they mean the same
  as "utilize", "select", "modify", "obtain" and "display". Don't invent technical terms.
- Put the useful information first. Use short sentences, active verbs and contractions where
  they sound natural. Vary the sentence length so the text reads smoothly.
- Skip obvious explanations, filler, marketing language, forced enthusiasm and reassurance.
  Don't add a closing sentence just to round off a paragraph.
- Avoid rhetorical questions, artificial contrasts, em dashes and repeated lists of three.
  A simple statement rarely needs a heading of its own.

### In-game text

- A status says what's happening. Keep common messages short. Players see them many times.
- A warning says what's wrong and, when possible, how to fix it. Name the button or setting
  the player needs. Don't blame the player or make the problem sound worse than it is.
- A tooltip explains what a setting does or what changes when the player uses it. Skip what
  the label already tells them.
- Keep useful details when shortening text. Only promise what the code actually does.

| Wordy | Plain |
| --- | --- |
| This train is currently operating in manual mode. | This train is in manual mode. |
| The requested quantity exceeds the available capacity. | You want 500, but only 300 will fit. |
| This setting determines the minimum quantity required for dispatch. | Trains don't come for less. |

Use examples like these only when the meaning fits and the game knows the details.

### Documentation

- Start with what the player wants to do. Show a small, realistic example when it explains
  something better than a rule.
- Explain the common case first. Cover exceptions where they matter. Leave out implementation
  details the player doesn't need.
- Write changelog entries about what changed for the player.

### Before finishing

Read each changed string where the player will see it. Would a person say it that way?
Is it accurate, useful and consistent with the rest of the mod? Can you make it simpler
without losing information?

Leave good text alone. When suggesting a rewrite, name the specific problem it solves.
"It sounds more polished" isn't enough.

## Factorio

- Mod code must stay Lua 5.2-compatible (Factorio's Lua).
- The game is Factorio 2.1. The API docs are local, in the `doc-html/` folder of the game's install.
- You can download headless Factorio for testing if you need it (rule 9). Prefer it to the installed game,
  unless you need to see the UI. Use the same version as the installed game. It only runs on Linux, so
  on Windows it needs WSL.

## Local development

Add `(experimental)` to the mod's title in every local test package, so that it can't be mistaken for
the build from the mod portal, e.g. `Otto (experimental)`. Change the `title` in `info.json`, and the
mod's name under `[mod-name]` in the locale files if it is there, because that one overrides the
title. Do this only in the package: never commit it, and never put it in a release.

## Code reviews

Check that the documentation still matches the code changes. Compare each change with all of these:

- `README.md`, and any other docs the mod has
- the in-game strings in `locale/`, such as tooltips and setting descriptions, and the messages
  written in the Lua code
- the newest entry in `changelog.txt`

Look for text that is now wrong and for new features that are not documented. Also check that these
places agree with each other. Report every mismatch as a review finding.

## Releasing

`<mod-name>` is the `name` in `info.json`.

Every mod needs a GitHub Actions workflow in `.github/workflows/` that runs all its tests on every
push. If a mod doesn't have one, add it before the next release. Tests that need the game use headless
Factorio there. Never release a commit that fails a test.

1. Fast-forward `main` to `experimental`.
2. Set the version in `info.json` and add the changelog entry (ask the owner first, rule 3).
3. Commit, then fast-forward and push `experimental`. Wait until all tests pass on GitHub for that
   commit. If one fails, fix it before you go on.
4. Tag that commit `vX.Y.Z`.
5. Build the zip with `git archive --prefix=<mod-name>/ -o <mod-name>_X.Y.Z.zip HEAD`.
   `.gitattributes` keeps dev-only files out of it.
6. Push `main` and the tag.
7. Run `gh release create vX.Y.Z` with the changelog entry as notes and the zip attached.
