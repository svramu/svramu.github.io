# Riding the Tiger Q&A (2026-12-10)

Reverse chronology: the newest question is at the top, Q0 (the first) is at the bottom.

Messages and replies only; tool output is left out.

---

## Q23

> yes they ar fine. commit, and let me chec locally once before publishing
>
> yes
>
> ah dont add each prompt as new qa if it can be added to the previous . 24 can be folded, and this too intoi 23. edit and amend
>
> oh has the draft merged to main? so just push will publish. right?
>
> yes
>
> dont push do the rest

## A23

Both stay as they are. I committed everything on `draft/riding-the-tiger` with the message `_posts - retitle to 'Ride the Tiger', shorten and rename`, after you approved it. Your local preview is at http://127.0.0.1:4000/posts/ride-the-tiger/ for you to check. Nothing is pushed.

From now on a follow-up goes into the previous entry where it fits, instead of getting a new one.

The draft is not merged into `main` yet, so pushing alone would not publish the article. Switch to `main`, merge `draft/riding-the-tiger`, then push `main`. As you asked, I amended the commit and merged the draft into `main` without pushing, so nothing is published.

---

## Q22

> mm... is the article complete? i feel so?

## A22

Yes, I'd call it complete. It opens with the problem, gives the stance, makes your two points ("See Less Code" and "Test the Test Plan") and closes on the image. At this length it doesn't need anything more.

Two optional touches:

- "the invariants hold and the architecture holds" repeats "hold". Your original wording was "the architecture functions under pressure"; the repeat came in with my cut.
- "You watch the top" leaves the reader to guess what the top is. One short example would settle it, but leaving it open is a fair choice.

It isn't published or even committed yet. When you're ready, the next step is to commit on the draft branch.

---

## Q21

> next q. yes rename file
>
> yes kepp capturing my q and your answer in -qa.md. i guess you have to change the _notes folder's ref too right?

## A21

I renamed the post to `_posts/2026-12-10-ride-the-tiger.md`, so its URL is now `/posts/ride-the-tiger/`. I also renamed the notes folder to `_notes/ride-the-tiger/` and the image folder to `assets/images/2026-12-10-ride-the-tiger/`, and updated the references to them. The `draft/riding-the-tiger` branch keeps its name.

The build and link check passed, and the new page shows the title "Ride the Tiger". Nothing is committed.

From now on I'll add each of your questions and my answer to `transcript-qa.md`.

---

## Q20

> next q. should it be riding or just ride, a direct verb? if that is a valid usgae
>
> capture as qa and make the change

## A20

Yes, "Ride the Tiger" is perfectly valid. It's an imperative, like a command or an invitation.

- **"Ride the Tiger"** is punchier and tells the reader what to do. It matches your line in the post, "Ride the tiger instead", and the direct voice of "See less code" and "Test the Test Plan".
- **"Riding the Tiger"** describes a situation or an ongoing practice. It sounds more reflective, and it echoes the proverb that someone riding a tiger finds it hard to get off, which suggests being stuck as much as being in control.

I'd go with **"Ride the Tiger"**, since your article is urging a stance. The description still reads well under it: "Why more rules won't save AI coding."

If you change it, the URL stays as `riding-the-tiger` because it comes from the filename. I can rename the file to match, which is easy while the post is unpublished.

The title is now "Ride the Tiger". The filename and URL still say `riding-the-tiger`. I captured this and the earlier exchanges that weren't in the file yet.

---

## Q19

> next q. yes make the change, and add Article tag like others

## A19

I made the change. The title is now "Riding the Tiger" and the description is "Why more rules won't save AI coding."

For "Article", your other posts use it as the category, so I set `categories: [Article]`. It replaces `[AI, Engineering]`; the existing tags still cover AI and engineering. If you meant a tag in addition to those categories, tell me and I'll switch it.

The build and link check passed, and nothing is committed.

---

## Q18

> next q. just advise me, i was thinking the title be split. the 1st is small, and the 2nd is ideal as description? the current desc is way too verbose

## A18

Yes, split it. I haven't changed anything.

```yaml
title: "Riding the Tiger"
description: "Why more rules won't save AI coding."
```

The short title matches the image and is easy to remember, and the second half already works as a complete sentence. Chirpy shows the description under the title, in the home page list and in link previews, so the two will still be read together. The post's URL comes from the filename, so it won't change.

The one cost is that "Riding the Tiger" alone doesn't say the post is about AI in search results or browser tabs. The description, tags and categories make up most of that, so I'd accept it.

If you'd rather the description reflect your two sections, you could use "See less code. Test the test plan." It's fresher, but it doesn't mention AI, so I'd go with your split.

---

## Q17

> yes fix that. next q. now i'm thinking about the new article, yes test is mostly written by ai. id dnt mean to focus on test, mm.. im saying , you test the test plan. if we can imagine the tests of the tests forming a pyramid, you watch the top levels. now, see less code is one section, this idea about testing the test is the second. change the post succinctly

## A17

I added your second idea to the post as its own section, after "See Less Code", and fixed the old link in `making-of.md`. The build and link check passed, and nothing is committed.

> ### Test the Test Plan
>
> The AI mostly writes the tests too. So you test the test plan. Imagine the tests, and the tests of those tests, forming a pyramid. You don't watch every level. You watch the top.

The first section is unchanged. This also answers the objection I raised earlier about the AI writing its own tests.

If readers might ask what "the top" is, one concrete example would help, such as "is every requirement and invariant covered?". I haven't added it, since that would be your call on what you meant.

---

## Q16

> just add to transcript, dont change anything yet. btw rename it to transcript-qa.md and follow the -qa format i used in [another] repo. ONLY the -qa file format, no other data from there.

## A16

Added the preview discussion, renamed the file to `transcript-qa.md` and put the whole transcript in the `-qa` layout: newest question on top, Q0 at the bottom. Only the layout was taken from the other repo. Nothing else was changed, and nothing is committed.

---

## Q15

> how do i run the local preview? it should be a section readme. right?

## A15

Yes, it should be in the README, which only linked to `AGENTS.md`. I added a "Local preview" section to `README.md` and pointed the earlier "Preview" bullet to it. To preview, run this from the repo's root folder; it works in your fish shell as written:

```bash
podman run --rm --init -it -p 127.0.0.1:4000:4000 -v "$PWD":/site -v tattvum-gems:/usr/local/bundle -w /site docker.io/library/ruby:3.3 bash -c 'bundle install && bundle exec jekyll serve -H 0.0.0.0'
```

Then open http://127.0.0.1:4000/ and press Ctrl-C to stop. It isn't committed.

The older "Usage" section further down still shows a plain `bundle exec jekyll serve`, which won't work without Ruby on the host. I left it alone; I can remove it if you like.

---

## Q14

> dont change making off. add to transcript.md

## A14

Added this exchange to `transcript.md` and left `making-of.md` unchanged. Nothing is committed.

---

## Q13

> where do i capture this discussion?

## A13

In `_notes/riding-the-tiger/`, which already holds this article's history. Jekyll doesn't publish it, but anything you commit there is visible on GitHub.

- **`making-of.md` (my recommendation):** add the decision to cut to a quarter, the five key ideas with how new each is, and the "tests pass, who cares" objection. It already has "Decisions" and "Ideas not used" sections, so it fits, and you'll find it again easily.
- **`transcript.md`:** add this exchange as messages and replies, if you also want the full record.

The long version of the post is already in git history (commit `52bdc83`), so you don't need to save a copy in `drafts/`.

Shall I add the summary to `making-of.md` and this exchange to `transcript.md`, leaving both uncommitted for you to review?

---

## Q12

> document these too in transcript
>
> _posts/2026-12-10-riding-the-tiger.md i want it minimized to 1/4 the size . btw what are key novel ideas said in the article?

## A12

I cut `_posts/2026-12-10-riding-the-tiger.md` from 561 words of body text to 124, a bit under a quarter. The front matter and both images are unchanged. The site build and link check passed. Nothing is committed, so `git diff` shows the change and `git restore` on that file brings back the long version.

The cut drops the two-posture comparison, the "Adaptation Beats Restriction" section, the three quoted reactions and the "80% of your intellect" line.

**Key ideas, and how new they are**

1. **The skiing posture.** You neither restrain the tiger nor just hang on: you build and adjust your gear while it runs. This is the freshest part, and the image carries it.
2. **Restraint hurts the one restraining.** Heavy review exhausts the team and loses the speed without making the code better. It's a vivid framing of a familiar complaint about process overhead.
3. **Don't read the code, or barely.** This is the boldest claim, though it is close to what people call "vibe coding". What sets yours apart is that you pair it with rigorous testing.
4. **Imagining requirements is the core skill.** Not new in itself, since requirements engineering has long said so, but well put for the AI context.
5. **Audit outcomes, not code.** This is established in test-driven and property-based testing; the article applies it to AI output.

So the contribution is mainly the metaphor and the stance, more than new techniques.

A sceptical reader will probably push back on "if the tests pass, who cares". Tests can miss security holes and maintainability problems, and the AI may have written the tests too. A sentence on what you would still check by eye would answer that, if you want to add one.

---

## Q11

> yes add the transcript. btw i dont want to publish it now, but want to commit, if poossible push to github too but not push yet

## A11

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

---

## Q10

> i copied the prompts please check the formating. also i was thinking, the repo has to be public for github pages, im fine if that is so. but only repo viewers in github will see it in github right? a normal website reader will not be confused by it right?they why git ignore?

## A10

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

---

## Q9

> yes, and if the imges are visualy and practically same , the downloads files of it can be deleted

## A9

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

---

## Q8

> all images can be made into jpg and stored, right? what will each size be? btw i want this internal for my rtef, but stored along. how?

## A8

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

---

## Q7

> what is a good way to capture this discussion for this article? and save the aiding images and prompts?

## A7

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

---

## Q6

> it works. thanks. btw what is the images size before and now, and how big a shave?

## A6

| Image | Before | Now | Saved |
|---|---|---|---|
| Top (skiing boy) | 2.22 MB | 240 KB | 89% |
| Bottom (struggle) | 9.35 MB | 358 KB | 96% |
| **Total** | **11.57 MB** | **598 KB** | **about 11 MB (95%)** |

Most of the saving comes from converting PNG to JPG at quality 85. The bottom image was also resized from 2688 × 1512 to 1600 × 900, and the top one kept its 1344 × 756. Your originals in Downloads are untouched.

---

## Q5

> ~/tattvum.com/svramu.github.io main
> ❯ podman stop gracious_mclaren
>
> WARN[0010] StopSignal SIGTERM failed to stop container gracious_mclaren in 10 seconds, resorting to SIGKILL
> gracious_mclaren
>
> will it work?

## A5

The warning is harmless: the container ignored the polite stop signal, so Podman forced it, and it's now stopped. I can't promise the preview works until it has run, so I'm running the build and link check now. It can take a few minutes and doesn't use port 4000.

**Yes, it works.** The build and link check passed in a Ruby 3.3 container, and the built page includes both images, the skiing boy at the top and the struggle at the bottom.

Run this from the repo folder (I added `--init` so it stops cleanly):

```bash
podman run --rm --init -it -p 127.0.0.1:4000:4000 -v "$PWD":/site -v tattvum-gems:/usr/local/bundle -w /site docker.io/library/ruby:3.3 bash -c 'bundle install && bundle exec jekyll serve -H 0.0.0.0'
```

Then open `http://127.0.0.1:4000/posts/riding-the-tiger/`. The gems are already installed, so it should start quickly. I tested the build, not the live server on port 4000.

While previewing, check how the top image is framed. The theme shows it in a slightly wider box than the picture, so a little may be trimmed from the top and bottom.

Nothing is committed or pushed yet. When you're happy with the preview, tell me to publish.

---

## Q4

> whatsup? why i see only one image at bottom? what are the sizes of image now?

## A4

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

---

## Q3

> yes please, and how do i preview it locally before publishing?

## A3

I'll build the post and check which image and preview tools this machine has.

Now I'll test the preview method itself: the same build and check that GitHub runs, inside a Ruby container, so nothing gets installed on your system.

---

## Q2

> im in process of writing a new article 'riding the tiger' in the doanloads folder. there are two md files, i dont know which is the right one, and alo i create two images, the adventourous one i want to show first, and the heavy one at last. does it make sense?

## A2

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

---

## Q1

> is this repo live? is this folder capable of publishing new article? what is the process for that?

## A1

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

---

## Q0

> what is this project?

## A0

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
