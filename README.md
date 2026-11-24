# blograker-test

Throwaway Hugo site for testing Blograker's publish flow against real GitHub.
Nothing deploys from this repo. Delete it when testing is done.

## Layout

- `hugo.toml`: site config
- `content/posts/`: two seed posts, one with YAML front matter, one with TOML
- `content/projects/`: a second section
- `layouts/`: bare templates so `hugo` builds without a theme
- `static/images/`: empty, for image uploads

## Build locally

    hugo server

## What to test from Blograker

1. Publish a new post: one commit, post plus any photos.
2. Edit a seed post and republish: one commit updating the file.
3. Edit a post on GitHub while a draft of it is open, then publish: conflict screen.
4. Publish a post whose slug already exists: slug prompt.
5. Add a branch ruleset or protection on `main`, then publish: protected-branch message.
6. Compare the blob SHA GitHub reports for a published post with `git hash-object <file>`.
