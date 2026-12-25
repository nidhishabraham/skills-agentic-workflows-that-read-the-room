---
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    allowed-files:
      - "site/content/github-info.md"
    draft: false
description: Update Mona's GitHub Info page from official GitHub news
engine:
  copilot-sdk: true
  id: copilot
intent: Keep Mona's GitHub Info page current with concise, practical updates from official GitHub sources.
name: update-github-info
strict: true
tools:
  edit: true
  web-fetch:
---

# Update GitHub Info

Read `notes/mona-notes.md` before drafting any changes. Follow its editorial
guidance and preserve the existing structure and tone of
`site/content/github-info.md`.

Use the web-fetch tool to retrieve:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Review the fetched content for recent, practical GitHub news that would help
developers learn GitHub faster. Select only information that is supported by
the fetched pages, and cite the GitHub Blog or GitHub Changelog source for every
new item. Also consider workflows from Awesome Copilot and cite that source when
you add an item based on it.

Update `site/content/github-info.md` with concise, useful additions or revisions.
Do not remove existing themes unless the fetched evidence clearly makes them
obsolete. Keep the change focused on the requested file.

Use the configured `create-pull-request` safe output to open a pull request for
Mona to review. The pull request title should summarize the update, and the body
should explain what changed and link to the fetched GitHub Blog and Changelog
sources and the Awesome Copilot workflows page. If the fetched information does
not justify a meaningful update, call `noop` with a brief reason instead of
opening a pull request.
