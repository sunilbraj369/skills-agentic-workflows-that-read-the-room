---
name: update-github-info
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
engine:
  id: copilot-sdk
tools:
  edit: true
  web-fetch: {}
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    reviewers: [mona]
---

Read `notes/mona-notes.md` and follow its editorial guidance.

Use `web-fetch` to review these sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Update `site/content/github-info.md` with concise, practical GitHub guidance based on relevant recent items. Cite the relevant source whenever an update comes from the GitHub Blog or Changelog. Do not change other files.
Open a pull request for Mona to review. 
Use a pull request title that mentions Mona or GitHub Info. 
Do not write directly to `main`;

Propose the update through the configured `create-pull-request` safe output and request `mona` as a reviewer. Do not write directly to the default branch.
