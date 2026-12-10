# Riding the Tiger: working session with Claude Code

Messages and replies only; tool output is left out.

## Ramu

what is this project?

## Claude

This is **Tattvum**, your personal blog ("Simplify. Automate."), served as a static site at `www.tattvum.com` according to the `CNAME` file.

- **Stack:** Jekyll with the [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) theme, set up from the Chirpy Starter template and hosted from your `svramu.github.io` repository.
- **Content:** `_posts/` holds Markdown articles dating from 2000 to 2026, on subjects such as OOP, software architecture, Java, open source and management. The many early "home page" entries look like archived snapshots of an older version of the site. The latest commit publishes "Long live the Agentic AI!".
- **Layout:**
  - `_config.yml` holds the site settings.
  - `_tabs/` holds the navigation pages.
  - `assets/` holds images and other static files.
  - `_plugins/posts-lastmod-hook.rb` handles "last modified" dates on posts.
- **Run locally:** `bundle exec jekyll serve`, then open `http://127.0.0.1:4000/`.

`README.md` is mostly the unchanged starter text, apart from the local-run example and your notes at the end.

`_config.yml` also has some settings you may want to fix:

- `url` is `https://svramu.github.io` rather than `https://www.tattvum.com`, so canonical links and the feed are likely to point at the GitHub address.
- The social links, Twitter username and contact email are still template placeholders.

## Ramu

is this repo live? is this folder capable of publishing new article? what is the process for that?

## Claude

**Yes, the site is live, and you can publish a new article from this folder.**

- **Live:** `https://www.tattvum.com` responds normally, and `svramu.github.io` redirects to it. It was last built on 3 May 2026, which matches your latest article.
- **Publishing:** your local `main` matches GitHub, and a dry-run push over SSH was accepted. Nothing was actually pushed.

**To publish**

1. Create `_posts/YYYY-MM-DD-short-title.md`:

   ```markdown
   ---
   layout: post
   title: "Your title"
   date: 2026-12-10 10:00 +0530
   categories: [Article]
   ---

   Your text in Markdown.
   ```

   To link to an older post, use `{% post_url 2026-02-25-agentic-is-dead-long-live-the-llm %}`.

2. Commit and push:

   ```bash
   git add _posts/YYYY-MM-DD-short-title.md
   git commit -m "_posts - publish 'Your title'"
   git push origin main
   ```

3. GitHub Actions then builds the site, checks it with `htmlproofer` and deploys it. A broken internal link or missing image will fail the build, and the old site stays up. Check the repository's [Actions tab](https://github.com/svramu/svramu.github.io/actions) to see the result.

**Things to watch**

- **No local preview on this machine:** Ruby and Bundler aren't installed. To preview before pushing, install them, run `bundle install`, then `bash tools/run.sh`.
- **Future dates:** Jekyll skips posts dated later than the build time, so a post dated ahead won't appear until a later build.
- **Wrong address in the feed:** the live feed links to `svramu.github.io` instead of `www.tattvum.com`, because of the `url` setting I mentioned. The redirect keeps those links working, and it's a one-line fix in `_config.yml`.

If you send me a draft or a topic, I can format it as a post and show it to you before anything is pushed.

## Ramu

im in process of writing a new article 'riding the tiger' in the doanloads folder. there are two md files, i dont know which is the right one, and alo i create two images, the adventourous one i want to show first, and the heavy one at last. does it make sense?

## Claude

**Yes, your order makes sense.** The boy gives readers the idea and the energy at once, and the struggling man at the end works as a warning about the alternative. Give that last image a short caption, such as "Or keep pulling on the rope.", so the post doesn't seem to end on defeat.

**Draft: start from the `REAL` one.** It's the fuller article, has the Jekyll header and makes the two postures clear. The shorter one has good lines you could borrow, especially "Mindless Care Only Slows the Beast" and the point about jagged AI behaviour. Its image placeholders are in the opposite order to what you want.

**Images**
- **First: `boy-grab-tiger-4.png`.** He has one ski and wood in his free hand, which matches "rig your equipment mid-motion", and the roaring tiger feels adventurous. Version 3 is the same scene with a calmer tiger. Versions 1 and 2 already have two skis, and their styles don't match your last image as well.
- **Last: `boy-grab-tiger-5-contrast.png`.** It shares the ink-and-watercolour style of version 4, so they look like a pair.

**To fix before publishing**
- **Broken image link:** the `REAL` draft points to `riding-the-tiger-vs-reining.jpg`, which isn't in Downloads or among your drafts' images. It would probably fail the build.
- **Spelling:** "reign in" should be "rein in", both in the text and in the image description.
- **Weights:** the text says "hind legs", but the picture shows the rock tied to the front legs.
- **Author line:** remove `author: S V Ramu`. The theme expects an author ID there, and your site settings already supply your name.
- **Image size:** the last image is 9 MB, so I'd convert both to compressed JPGs.
- **Watermark:** the last image has a small sparkle mark in the bottom-right corner. Keep or crop it, as you like.

Shall I put together the post from the `REAL` draft in this repo, with version 4 at the top, the struggle image at the end and the fixes above, for you to review without committing or pushing?

## Ramu

yes please, and how do i preview it locally before publishing?

## Claude

I'll build the post and check which image and preview tools this machine has.

Now I'll test the preview method itself: the same build and check that GitHub runs, inside a Ruby container, so nothing gets installed on your system.

## Ramu

whatsup? why i see only one image at bottom? what are the sizes of image now?

## Claude

**The first image is still there.** It's set in the post's header (`image:`) rather than in the body, so a plain Markdown viewer only shows the bottom one. The Chirpy theme should put it at the top of the page and use it for link previews. I haven't confirmed that, because the test build didn't finish.

| Position | File | Dimensions | Size now | Original |
|---|---|---|---|---|
| Top | `riding-the-tiger.jpg` | 1344 × 756 | 240 KB | 2.2 MB |
| Bottom | `reining-in-the-tiger.jpg` | 1600 × 900 (was 2688 × 1512) | 358 KB | 9.4 MB |

**Preview locally**

You don't have Ruby installed, but Podman can run it in a container. From the repo folder:

```bash
podman run --rm -it -p 127.0.0.1:4000:4000 -v "$PWD":/site -v tattvum-gems:/usr/local/bundle -w /site docker.io/library/ruby:3.3 bash -c 'bundle install && bundle exec jekyll serve -H 0.0.0.0'
```

When it says `Server running`, open `http://127.0.0.1:4000/posts/riding-the-tiger/`. Press Ctrl-C to stop it. The first run is slow because it installs the gems.

**One leftover:** the test container I started, `gracious_mclaren`, was still running 8 minutes after you interrupted. It isn't using port 4000, but it shares the gem storage with the command above, so stop it first:

```bash
podman stop gracious_mclaren
```

Your `stratroom-db` container is separate, so leave it running. The new post and images are still uncommitted, and nothing has been pushed.

## Ramu

~/tattvum.com/svramu.github.io main
❯ podman stop gracious_mclaren

WARN[0010] StopSignal SIGTERM failed to stop container gracious_mclaren in 10 seconds, resorting to SIGKILL
gracious_mclaren

will it work?

## Claude

The warning is harmless: the container ignored the polite stop signal, so Podman forced it, and it's now stopped. I can't promise the preview works until it has run, so I'm running the build and link check now. It can take a few minutes and doesn't use port 4000.

**Yes, it works.** The build and link check passed in a Ruby 3.3 container, and the built page includes both images, the skiing boy at the top and the struggle at the bottom.

Run this from the repo folder (I added `--init` so it stops cleanly):

```bash
podman run --rm --init -it -p 127.0.0.1:4000:4000 -v "$PWD":/site -v tattvum-gems:/usr/local/bundle -w /site docker.io/library/ruby:3.3 bash -c 'bundle install && bundle exec jekyll serve -H 0.0.0.0'
```

Then open `http://127.0.0.1:4000/posts/riding-the-tiger/`. The gems are already installed, so it should start quickly. I tested the build, not the live server on port 4000.

While previewing, check how the top image is framed. The theme shows it in a slightly wider box than the picture, so a little may be trimmed from the top and bottom.

Nothing is committed or pushed yet. When you're happy with the preview, tell me to publish.

## Ramu

it works. thanks. btw what is the images size before and now, and how big a shave?

## Claude

| Image | Before | Now | Saved |
|---|---|---|---|
| Top (skiing boy) | 2.22 MB | 240 KB | 89% |
| Bottom (struggle) | 9.35 MB | 358 KB | 96% |
| **Total** | **11.57 MB** | **598 KB** | **about 11 MB (95%)** |

Most of the saving comes from converting PNG to JPG at quality 85. The bottom image was also resized from 2688 × 1512 to 1600 × 900, and the top one kept its 1344 × 756. Your originals in Downloads are untouched.

## Ramu

what is a good way to capture this discussion for this article? and save the aiding images and prompts?

## Claude

I'd keep a short "making of" note next to the post, plus the raw transcript as a backup.

```
_notes/riding-the-tiger/
  making-of.md    # key decisions, the prompts, which image you chose and why
  transcript.txt  # this conversation
  drafts/         # your two .md drafts
  images/         # all five image versions, as compressed JPGs
```

- **Not on the website:** Jekyll skips this underscore folder, so it won't appear on your site. If your GitHub repo is public, though, anyone can still read it there once you push it.
- **Transcript:** type `/export` here to save the conversation to a file. Read it through before committing, since it includes local paths and machine details.
- **Image prompts:** I don't have them, and I found none stored in the PNG files. Copy them from the tool you used (probably Gemini, judging by the sparkle mark) into `making-of.md`, noting which prompt made which version.
- **Originals:** the PNGs total about 19 MB. Back them up outside git and commit only compressed copies, so the repo stays small.

The making-of note could also become a follow-up post: how you got from five images and two drafts to one article.

Should I create that folder, with the drafts, compressed images and a `making-of.md` that has blank spaces for your prompts? I wouldn't commit or push it.

## Ramu

all images can be made into jpg and stored, right? what will each size be? btw i want this internal for my rtef, but stored along. how?

## Claude

**Yes, all five can be JPGs.** I converted them temporarily to measure, at full size and quality 85:

| Image | PNG | JPG |
|---|---|---|
| 1 | 2.57 MB | 303 KB |
| 2 | 2.47 MB | 287 KB |
| 3 | 2.41 MB | 283 KB |
| 4 | 2.22 MB | 240 KB |
| 5 (2688 × 1512) | 9.35 MB | 1.01 MB |
| **Total** | **19.0 MB** | **2.1 MB (89% smaller)** |

**Keeping it private but alongside:** your GitHub repo is public, so these notes must not be committed to it. Keep them in `_notes/` inside the project folder and tell git to ignore it locally:

```bash
mkdir -p _notes/riding-the-tiger
echo '_notes/' >> .git/info/exclude
```

Git won't pick the folder up with `git add .`, and Jekyll won't publish it. The exclude entry itself also stays on your machine.

The catch is that **it has no backup**. A fresh clone won't include it, and `git clean -x` would delete it. If you want history and a backup, run `git init` inside `_notes/` and push it to a separate **private** GitHub repo. It sits in the same folder but is tracked on its own.

I suggest doing both: exclude it now, and add the private repo if the notes become something you'd hate to lose. Shall I create the folder with the exclude entry, JPG copies of all five images, both drafts and a `making-of.md`?

## Ramu

yes, and if the imges are visualy and practically same , the downloads files of it can be deleted

## Claude

The full-size crop looks the same in both, PNG on the left and JPG on the right. All five keep their original dimensions, so I'm deleting the PNGs as you asked.

Done. The notes folder is set up and git ignores it.

`_notes/riding-the-tiger/` (2.1 MB):
- `images/`: all five as JPGs at full size
- `drafts/`: copies of both drafts
- `making-of.md`: the decisions we made, unused ideas from the shorter draft, and blank spaces for your prompts

I deleted the five PNGs from Downloads. They looked the same as the JPGs in the crop I checked, and the measured difference was similarly small for all five. JPG still loses a little detail, and the PNGs can't be restored from here. The two drafts are still in Downloads.

**Left for you**
1. Paste your image prompts into `making-of.md`.
2. Type `/export` and save the conversation as `_notes/riding-the-tiger/transcript.txt`.
3. When you're ready, tell me to publish. Only the post and its two images will be committed.

The notes exist only on this machine, so back them up or set up the private repo if you want to keep them safe.

## Ramu

i copied the prompts please check the formating. also i was thinking, the repo has to be public for github pages, im fine if that is so. but only repo viewers in github will see it in github right? a normal website reader will not be confused by it right?they why git ignore?

## Claude

You're right, so I'm removing the ignore entry. I'm also tidying the prompt formatting without changing your wording.

**Yes, you have it right.** Website readers won't see `_notes/`, because Jekyll doesn't publish it. Only people browsing the repo on GitHub will, including the file history once pushed.

**Why I used git ignore:** you said you wanted the notes internal, so I kept them out of the public repo. Since you're fine with GitHub viewers seeing them, there's no need. I removed the ignore entry, and committing the notes also gives you a backup. You don't need the separate private repo.

**Formatting:** your prompts are all there. I made these changes:
- Put each prompt in a quote block, so it stands apart from the notes.
- Split the long version 5 prompt into its two paragraphs.
- Changed "nanon banana" to "Nano Banana".

I left the typos inside the prompts, since they're a record of what you typed.

**Before publishing**
- The version 5 text includes your original request for the article as well as the image. That's a nice record of how the post started, as long as you're happy for GitHub viewers to read it.
- The transcript isn't saved yet. If you add it with `/export`, skim it first, because it will be public too and may include local paths or your email.

When you're ready, say "publish". I'll commit the post, its two images and `_notes/`, then push to `main`, which puts the article live.

## Ramu

yes add the transcript. btw i dont want to publish it now, but want to commit, if poossible push to github too but not push yet

## Claude

I'll build the transcript from this session's log, keeping only our messages and my replies, then commit on a separate branch so it can't publish by accident.

Committed locally as `52bdc83`, with the transcript. **Nothing is pushed, and nothing is published.**

I committed to a new branch, `draft/riding-the-tiger`, so a routine push of `main` can't publish it by accident.

**Transcript:** it's `_notes/riding-the-tiger/transcript.md`, with our messages and my replies and no tool output. I shortened home folder paths, and a scan for email addresses and passwords found nothing. It stops just before this reply.

**Getting it onto GitHub without publishing** (when you want to):

```bash
git push -u origin draft/riding-the-tiger
```

Your deploy workflow only runs on pushes to `main` or `master`, so this backs up the draft without changing the website. The draft and notes would be visible to anyone browsing the repo.

**Publishing later**

1. If it's no longer 10 December, change the date in the post's header and filename. The image folder can keep its name.
2. Commit that change on the draft branch.
3. Run:

   ```bash
   git switch main
   git merge draft/riding-the-tiger
   git push origin main
   ```

You're on the draft branch now, so the local preview command still shows the new post.

## Ramu

document these too in transcript
