---
name: update-github-info
description: Refresh Mona's GitHub Info page with practical updates from official GitHub Blog sources.
intent: Keep Mona's GitHub Info page current with concise, practical developer guidance backed by recent official GitHub Blog and Changelog sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch:
safe-outputs:
  create-pull-request:
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md` first. Use Mona's notes as the editorial requirements: keep summaries short and practical, help developers learn GitHub faster, and cite the source for every update.

Fetch these sources:
- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Select only recent, verifiable developments and useful workflow examples that help developers and fit the page's existing themes. Cite each addition with a direct link to its source. Do not invent details or treat an announcement as generally available unless its source says so.

Update `site/content/github-info.md` in place, preserving its structure and editorial angle. Add concise summaries with direct source links. Keep changes limited to that file.

If neither source contains a suitable new item, or the existing page already covers the useful information, make no changes and call `noop` with a brief reason. Otherwise, propose one pull request with a concise title and description that summarize the additions, link their sources, and make clear the changes are for Mona's review. Do not push to or modify `main` directly, and do not merge the pull request.
