---
name: update-github-info
description: Refresh GitHub Info with concise, sourced updates from the GitHub Blog and Changelog.
intent: Keep Mona's GitHub Info website current with practical, verified updates for developers.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit: true
  web-fetch:
  github:
    mode: gh-proxy
    toolsets: [default]
network:
  allowed:
    - github.blog
    - github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[GitHub Info] "
    base-branch: main
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Refresh [site/content/github-info.md](../../site/content/github-info.md) with a small number of timely, useful updates for GitHub developers.

1. Read `notes/mona-notes.md` and the current `site/content/github-info.md` before drafting.
2. Web fetch both `https://github.blog/latest/` and `https://github.blog/changelog/`. Use only information verified on those pages; do not infer details from headlines alone.
3. Select up to three recent updates that are practical for developers and fit Mona's editorial angle. Update the existing page in place, preserving its useful content and structure. Add concise summaries with direct links to the original GitHub Blog or Changelog sources, clearly identifying each source. Do not copy article text.
4. Use `https://awesome-copilot.github.com/workflows/` only as an optional workflow-format reference, never as a source for website content.
5. Before proposing a change, check for an existing open pull request from this workflow that already proposes the same update. If there is no worthwhile, verified update or the change is already proposed, use `noop` and briefly explain why. If a required page or source cannot be read, report the incomplete work instead of guessing.
6. Propose the single-file change through the configured `create-pull-request` safe output. The pull request is for Mona to review; summarize the selected updates and cite their sources in its description. Do not write directly to `main` or use another write mechanism.
