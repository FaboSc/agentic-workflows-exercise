---
name: update-github-info
description: Propose concise, source-backed updates to Mona's GitHub Info page.
intent: Keep Mona's GitHub Info page current with practical, source-backed GitHub guidance.
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
tools:
  edit: true
  web-fetch:
  github:
    toolsets: [default]
network:
  allowed:
    - copilot
    - awesome-copilot.github.com
    - github.blog
    - github.com
engine:
  id: copilot
  copilot-sdk: true
safe-outputs:
  create-pull-request:
    max: 1
    draft: false
    reviewers: [mona]
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`. Fetch these sources
with the web-fetch tool:
https://github.blog/latest/,
https://github.blog/changelog/, and
https://awesome-copilot.github.com/workflows/.
Use only information supported by those pages or the current content.

Select only recent, practical updates that help developers learn GitHub faster.
Keep summaries short, avoid repeating existing themes, and cite each Blog,
Changelog, or Awesome Copilot item with a link to its source. Preserve the page's
existing focus and edit only `site/content/github-info.md`.

If there is a useful, non-duplicate update, make the focused edit and open one
non-draft pull request for Mona (`mona`) to review. Explain the changes and link
their sources in the pull request description. Do not merge the pull request.
Do not write directly to `main`.
Rely on`safe-outputs` with `create-pull-request`.
If neither source contains a useful update, or the evidence is insufficient,
make no edit and call `noop` with a brief reason.
