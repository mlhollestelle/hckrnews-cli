# hckrnews-cli

Skim the [hckrnews.com](https://hckrnews.com/) top 10 / top 20 Hacker News headlines in your terminal, read the comments right there, and open the article (or the discussion) in your browser.

Uses hckrnews.com's own data and the same "top N" cut-off, so the list matches the website. Pure Python, no dependencies.

## Install

```bash
uv tool install git+https://github.com/mlhollestelle/hckrnews-cli
# or: pipx install git+https://github.com/mlhollestelle/hckrnews-cli
```

From a local clone: `uv tool install .`

## Usage

```bash
hn          # interactive top 10
hn -20      # interactive top 20
hn -d 1     # yesterday
hn -p       # print the list and exit
hn -o 3     # open story 3's link
hn -c 3     # read story 3's comments in the terminal
hn -c 3 -w  # open story 3's discussion in the browser instead
```

Keys: `↑↓`/`jk` move · `Enter`/`o` article · `c` comments · `C` discussion in browser · `b` both in browser · `t` top 10/20 · `←→`/`hl` day · `r` refresh · `q` quit

In the comment viewer: `↑↓`/`jk` scroll · `Space`/`b` page · `n`/`p` next/previous thread · `o` article · `C` open in browser · `q`/`←` back.

Comments come from the [HN Algolia API](https://hn.algolia.com/api), with top-level comments in Hacker News' own ranking order. Run with `-w`/`--web` to make `c` open the discussion in your browser, as before.

On WSL, links open in your Windows browser.

Note: early in the day "top 10" shows fewer stories, because the cut-off scales with how much of the day has passed, just as on the website.
