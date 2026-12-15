# GitHub Stats Card Types — Reference

Catalog of stats-card types for profile READMEs, researched for the AliesterEroan profile.
Current profile uses: GitHub Stats + Streak + Top Languages (compact) + Contribution Snake.

## 1. github-readme-stats (anuraghazra)

Repo: https://github.com/anuraghazra/github-readme-stats
Note: upstream is unmaintained; successor is GitHub Stats Extended. Our fork: github-readme-stats-one-bice.vercel.app

| Card | Endpoint | Shows | Notes |
|---|---|---|---|
| GitHub Stats Card (current) | `/api` | stars, commits, PRs, issues, rank ring | intrinsic 495x195 on our fork |
| Top Languages — normal | `/api/top-langs/` | languages with % and bars | 300x285 default |
| Top Languages — compact (current) | `/api/top-langs/?layout=compact` | languages with stacked bar | 350x165 on our fork (upstream 300x165) |
| Top Languages — donut | `/api/top-langs/?layout=donut` | donut chart | layout variant only |
| Top Languages — donut-vertical | `/api/top-langs/?layout=donut-vertical` | vertical donut | layout variant only |
| Top Languages — pie | `/api/top-langs/?layout=pie` | pie chart | layout variant only |
| WakaTime Stats Card | `/api/wakatime` | coding time per editor/language | needs WakaTime account |
| Repo Pin / Extra Pins | `/api/pin` | pinned repo cards | pin your own repos |
| Gist Pin | `/api/gist` | gist card | pin a gist |

Top-langs extras: `card_width` exists (fork adds +50: pass 370 -> true 420). `langs_count`, `hide`, `exclude_repo` available.

## 2. Streak Stats (DenverCoder1)

Repo: https://github.com/DenverCoder1/github-readme-streak-stats
Endpoint: streak-stats.demolab.com

| Card | Shows | Notes |
|---|---|---|
| Contribution streak (current) | current streak, longest streak, total contributions | params: background, border, stroke, ring, fire, currStreakNum, sideNums, currStreakLabel, sideLabels, dates. Set fire=ring for single-tone ring. |

## 3. GitHub Profile Summary Cards (vn7n24)

Repo: https://github.com/vn7n24fzkq/github-profile-summary-cards
Host: github-profile-summary-cards.vercel.app — needs own deployment or Action

| Card | Endpoint (`/api/cards/…`) | Shows |
|---|---|---|
| Profile Details | `profile-details` | avatar, join date, contribution summary |
| Repos Per Language | `repos-per-language` | donut by repo count |
| Most Commit Language | `most-commit-language` | donut by commit language |
| Stats | `stats` | commits/PRs/issues totals |
| Productive Time | `productive-time` | heatmap of commit hours (needs timezone) |

## 4. Other popular generators

| Card / tool | Repo / host | Shows |
|---|---|---|
| Activity Graph | Ashutosh00710/github-readme-activity-graph | line graph, last 31 days contributions |
| Profile Trophy | ryo-ma/github-profile-trophy | trophy icons (stars, commits, followers, repos…) |
| Contribution Snake (current) | Platane/snk | snake eating your contribution graph |
| Typing SVG | readme-typing-svg.demolab.com | animated typing lines (current) |
| Dynamic badges | img.shields.io | live counters, e.g. public_repos via JSON query |

## Rendering rules that matter (measured)

- GitHub strips `style`, `class`, `bgcolor`, `border` from tables/images.
- Table cells always get Primer padding (6px/13px) + zebra row backgrounds (#f6f8fa light / #151b23 dark); cannot be overridden.
- Every image gets `max-width:100%` (shrink-only). `height=` becomes a max-height cap. `width="100%"` is the only thing that fills a cell.
- Card colors are baked into the SVG via URL params (bg_color/title_color/text_color/icon_color/border_color for stats/languages; background/border/stroke/ring/fire for streak).

Last updated: 2026-12-15
