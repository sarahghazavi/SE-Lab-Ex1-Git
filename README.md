# Software Engineering Lab 1 — Git Collaboration

**DevSync** is a static landing page for a fictional team-collaboration product,
created as a two-person **Git and GitHub workflow exercise**. The central result
of this lab is its development history: feature and hotfix branches, pull
requests, merges, conflict resolution and GitHub Pages deployment.

**Team:** Sara Ghazavi and Zahra Ghassabi.

## What this repository demonstrates

- Team development using `main`, `develop`, feature and hotfix branches.
- Pull-request-based integration and merge history.
- Documented merge-conflict resolution exercises.
- Task planning and coordination described in the original report.
- GitHub Actions deployment of a static project to GitHub Pages.
- A historical two-remote workflow using GitHub and Hamgit.

The original commits and pull requests are part of the coursework evidence and
are retained alongside the source and report.

## Demo and local preview

- [GitHub Pages demo](https://sarahghazavi.github.io/SE-Lab-Ex1-Git/)
- [Development history](https://github.com/sarahghazavi/SE-Lab-Ex1-Git/commits/main/)
- [Pull requests](https://github.com/sarahghazavi/SE-Lab-Ex1-Git/pulls?q=is%3Apr)

The frontend uses plain HTML, CSS and JavaScript. To preview it locally, run this
from the repository root with Python 3:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000/>. The page includes responsive navigation, a saved
light/dark theme, section-reveal effects and animated counters.

## Files and documentation

| Path | Purpose |
| --- | --- |
| [index.html](index.html) | Static DevSync landing page |
| [css/style.css](css/style.css) | Layout, theme and responsive styling |
| [js/script.js](js/script.js) | Navigation, theme persistence and page interactions |
| [deploy.yml](.github/workflows/deploy.yml) | Existing GitHub Pages deployment workflow |
| [Full lab report — فارسی](docs/lab-report.md) | Original workflow narrative, team details and course answers |
| [Submitted PDF report](SE-Lab-Ex1-Report.pdf) | Original report attachment |

## Course context and contribution history

This repository is retained as a **Git collaboration case study** with a small
frontend demo. The full report preserves the original workflow evidence and
[Hamgit mirror reference](https://hamgit.ir/selab-team-ghazavi-ghassabi/selab-ex1-git).
Its synchronization hashes and branch-protection notes describe the lab session;
they are historical records, rather than a live status report for those services.

The HTML, CSS, JavaScript, deployment configuration and PDF are unchanged by this
documentation update.
