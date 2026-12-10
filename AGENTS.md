# AGENTS.md

Tattvum blog: Jekyll with the Chirpy theme, served at https://www.tattvum.com from this public repo.

## Publishing

- Pushing `main` publishes the site (GitHub Actions). Never push `main` unless the user asks to publish.
- Write unpublished work on a `draft/<slug>` branch. Pushing it does not publish, but it is visible on GitHub.
- Posts go in `_posts/YYYY-MM-DD-slug.md`, their images in `assets/images/YYYY-MM-DD-slug/` as compressed JPG.
- Per-article notes, drafts and prompts go in `_notes/<slug>/`. Jekyll does not publish it.
- Everything committed is public: no email addresses, secrets or machine paths.
- Keep the author's voice and wording. Suggest edits to the prose; make them only when asked.

## Commits

- One succinct headline, no body. Follow the existing prefix style, e.g. `_posts - ...`.
- Never add `Co-Authored-By` or an agent signature.
- Show the proposed commit message and get approval before committing.

## Preview and validation

Ruby is not installed on the host; use Podman. Preview at http://127.0.0.1:4000/:

```bash
podman run --rm --init -it -p 127.0.0.1:4000:4000 -v "$PWD":/site -v tattvum-gems:/usr/local/bundle -w /site docker.io/library/ruby:3.3 bash -c 'bundle install && bundle exec jekyll serve -H 0.0.0.0'
```

Before saying a post is ready, run the same build and check as `.github/workflows/pages-deploy.yml`:

```bash
podman run --rm --init -v "$PWD":/site -v tattvum-gems:/usr/local/bundle -w /site docker.io/library/ruby:3.3 bash -c 'bundle install && JEKYLL_ENV=production bundle exec jekyll build -d /tmp/site && bundle exec htmlproofer /tmp/site --disable-external --ignore-urls "/^http:\/\/127.0.0.1/,/^http:\/\/0.0.0.0/,/^http:\/\/localhost/"'
```

## Working style

- Inspect existing posts and conventions before introducing new patterns.
- State the plan before editing.
- Make small, focused changes; leave unrelated files alone.
- Report which checks ran and their results.
