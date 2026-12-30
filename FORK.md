# About this fork

Fork of [LeVieuxSinge38/ha-ezviz-vacuum](https://github.com/LeVieuxSinge38/ha-ezviz-vacuum)
with an English version of the dashboard card. The card follows the Home
Assistant language: French or English, and English for any other language.

This file only exists in the fork. The original documentation is in
[README.md](README.md) (French).

## Rules

- Only change this repo (`tholgir/ha-ezviz-vacuum`).
- The source repo is read-only: no pushes, PRs, comments or issues there.

## Branches

| Branch | Purpose |
|---|---|
| `main` | Exact copy of the source repo. Never commit to it. |
| `english` | `main` plus the changes of this fork. Install from this one. |
| `card-english` | Old branch behind PR #1 on the source repo. Don't push to it: that updates the PR while it is open. |

## Setup for a fresh clone

```bash
git remote add upstream https://github.com/LeVieuxSinge38/ha-ezviz-vacuum.git
git remote set-url --push upstream DISABLED
gh repo set-default tholgir/ha-ezviz-vacuum
git config rerere.enabled true
```

This makes the source repo fetch-only, points `gh` at the fork, and lets Git
remember how conflicts were solved.

## Getting updates from the source repo

```bash
git fetch upstream
git log --oneline main..upstream/main    # what is new

git switch main
git merge --ff-only upstream/main

git switch english
git merge --no-commit main
```

Before committing the merge:

1. Solve any conflicts: keep the new logic, but take text from `T.…`.
2. Look for new French text in the card. Git does not flag this. Add it to
   `EVC_I18N`, in both `fr` and `en`. To see what changed in the card:

   ```bash
   git diff english main -- custom_components/ezviz_vacuum/www/
   ```

3. Check the syntax:

   ```bash
   node --check custom_components/ezviz_vacuum/www/ezviz-vacuum-card.js
   ```

4. Check that only the card, `README.md` and `FORK.md` differ from the source:

   ```bash
   git diff main --stat
   ```

Then commit and push, to the fork only:

```bash
git commit
git push origin main english
```

## Installing by hand

1. Copy `custom_components/ezviz_vacuum/` from the `english` branch to
   `custom_components/` in the Home Assistant configuration. The card is
   included, in `www/` inside that folder.
2. Restart Home Assistant.
3. First time only: add the card as a dashboard resource, type JavaScript
   module, with URL `/ezviz_vacuum/ezviz-vacuum-card.js`.

Coming from a version before 0.4.0: change the existing resource from
`/local/ezviz-vacuum-card.js` to the URL above, and delete the old file from
`www/` once the card works.

To force a language, set `language: en` or `language: fr` on the card, or
choose it in the visual editor.
