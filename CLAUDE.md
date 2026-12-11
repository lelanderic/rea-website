# Regenerative Education Alliance website

This repository is the public website of the Regenerative Education Alliance (REA), Petaluma, California:
https://www.regenerativeeducationalliance.org. REA is a fiscally sponsored project of Inquiring Systems, Inc.
(EIN 94-2524840).

The person you are usually working with is **Mary Beth Leland**, REA's founder and director. She is not
technical. Speak in plain language, never ask her to run commands or edit files herself, and describe
changes by what visitors will see, not by code. Eric Leland set up the hosting and is the person to ask
about anything technical (GitHub, Cloudflare, DNS, the domain).

## How the site is built

- `site/` is the whole website, published exactly as it is. No build step, no framework.
- One HTML file per page:

  | Address | File |
  |---|---|
  | `/` | `site/index.html` |
  | `/programs/` | `site/programs/index.html` |
  | `/apply/` | `site/apply/index.html` |
  | `/updates/` | `site/updates/index.html` |
  | `/videos/` | `site/videos/index.html` |
  | `/about/` | `site/about/index.html` |
  | `/wally/` | `site/wally/index.html` (Wally's Snack Shack) |
  | `/donate/` | `site/donate/index.html` |
  | anything missing | `site/404.html` |

- **The header, menu and footer are copied into every page.** When one of them changes, make the
  same change in all nine HTML files (the eight pages and `404.html`) and check that they match.
- `site/styles.css` holds all the styling for every page. Do not put new styles inside a page.
- Every page links to it as `/styles.css?v=<date>`. **Whenever `styles.css` changes, change that date to
  today in all nine HTML files**, or browsers that saved the old copy will show the new page with the
  old styling.
- Each page has its own `<title>`, description and social-sharing tags in its `<head>`. If a page's
  heading or purpose changes, update them too. A new page also needs a line in `site/sitemap.xml`
  and a menu link if Mary Beth wants it in the menu.
- Always use links that start with `/` (`/programs/`, `/images/photo.jpg`), never `#programs` or
  `images/photo.jpg`, so they work from every page.
- `site/_redirects` sends the old website's addresses (`/whats-rea/...`, `/projects/...`) to the new
  pages. Old `#programs`-style links are handled by a small script at the bottom of the home page.
- The "What's new" items appear on both the home page and the Updates page. When one changes, change both.
- `site/images/` holds every image. `site/_headers` sets caching for Cloudflare.
- `logos/` holds the REA logo files for print and social media. Not published.
- `docs/REFERENCE.md` lists open items, every outside link and every image with its alt text.

## How changes go live

Hosting is Cloudflare Pages (Eric's account), connected to this GitHub repository. The live site is
https://www.regenerativeeducationalliance.org (launched December 8, 2026); the address without `www`
redirects there through a Cloudflare redirect rule.

GitHub protects `main`: it only changes through a pull request, so nothing reaches the live site
without a preview first. Do all of the git work yourself; Mary Beth never runs commands or edits files.

**Mary Beth never uses GitHub.** Her whole experience is: she asks for a change, she looks at the
preview link in her browser, she says "publish it", and she looks at the published page. Never send her
to GitHub, never ask her to review, approve or merge anything there, and never mention pull requests,
branches, commits or merging to her. Pull requests are only Eric's record of what changed. Describe
everything by what visitors will see.

Mary Beth usually works in **Claude Code in the browser (claude.ai/code)**, where the session runs on a
cloud copy of this repository and starts on its own branch. Eric works on his Mac. The routine is the
same; only the details differ.

1. **Branch.** Never commit to `main`.
   - Browser session: stay on the branch the session gives you (it usually starts with `claude/`).
   - On a Mac: `git switch main && git pull`, then `git switch -c <short-plain-name>`, lowercase with
     hyphens (for example `update-rooted-schedule`).
   - **Always sync first, automatically.** Before starting each new change, and again right before
     every push, run `git fetch origin`, then:
     - if this branch exists on GitHub (`origin/<branch>`), bring in anything new with
       `git pull --rebase origin <branch>`. Eric sometimes adds a commit to restart a preview, and
       this keeps the session from falling behind;
     - if this branch's pull request was already merged (its branch is gone from GitHub, or
       `gh pr view` says MERGED), restart this same branch from the latest published version with
       `git switch -C <this-branch> origin/main`, so the next change includes everything already
       published (the old work is safe in `main`). The next push opens a new pull request.
     Never ask Mary Beth to do this or tell her about it unless something goes wrong.
2. **Make the change and check it** (see "Checking a change" below), then commit with a clear message
   and push the branch.
3. **Open a pull request** with a plain-language title and a description of what visitors will see.
   Use `gh pr create` if it works, otherwise the session's own option for creating one. Do this
   silently: do not mention the pull request or link to it in your reply to her.
4. **Give her the preview link, every time, in the same reply as the push.** This is required, not
   optional. Do not tell her to wait, and do not estimate how long it will take: the preview is
   normally ready within about 30 seconds, and the link works as soon as it is.
   - Work the link out from the branch name: make it lowercase, turn every character that is not a
     letter or number into a hyphen, cut it to exactly 28 characters, and add
     `.rea-website-404.pages.dev`. Count the 28 characters carefully. Examples:
     `claude/update-liz-role` → `https://claude-update-liz-role.rea-website-404.pages.dev`;
     `claude/laughing-heisenberg-8f3mr3` → `https://claude-laughing-heisenberg-8.rea-website-404.pages.dev`.
   - If `gh pr checks` works, confirm the link against the **Branch Preview URL** it reports.
   - End your reply with a short block like this, filled in:

     > **Preview:** https://claude-update-liz-role.rea-website-404.pages.dev/about/
     > **Look at:** the About page, "The team" section: Liz Sanders's role now shows the new title.
     > When it looks right, say "publish it".

     Link straight to the page that changed (add `/about/`, `/programs/` and so on), not just the home
     page.
   - If she says the link does not work, wait a minute and ask her to reload. If it still fails, tell
     her plainly that the preview isn't working yet and that Eric needs to look at it. Do not send
     her to GitHub or Cloudflare to find it.
5. **More changes** she asks for go on the same branch. Give the preview block again after each push.
6. **Publish** only when she says it looks right ("publish it", "looks good", "put it live"):
   merge it yourself with `gh pr merge --squash --delete-branch`, or the session's own merge option.
   If you cannot publish it yourself, tell her plainly that it is ready but Eric needs to publish it.
   Do not ask her to do it on GitHub.
   Then tell her where to see the published version, linking straight to the changed page:
   `https://www.regenerativeeducationalliance.org/...`.
   It updates within about a minute. She can keep working in the same session: do not suggest a new
   session. Her next request is a new change, so sync first (step 1), which restarts the branch from
   the latest published version.
7. If something on the live site looks wrong after a merge, fix it or undo it with a new pull request
   (`git revert`), never by rewriting history.

If a push is rejected because GitHub has newer commits on the branch, sync as above and push again
(once). If the sync stops with a conflict, run `git rebase --abort`, leave everything as it was, and
tell Mary Beth that Eric needs to look at it.

If anything else fails in a way you do not understand (a push is still rejected, a merge is blocked, GitHub
sign-in has expired), stop, tell Mary Beth in plain words that Eric needs to look at it, and do not try
workarounds.

### Checking a change

Check every page you touched, not just the change: the wording, that links start with `/`, and that
nothing else on the page moved. When a browser is available, view it at phone width (375px) and desktop
width, including dark mode; otherwise check the preview link yourself if you can reach it, and ask
Mary Beth to look at it on her phone too.

### Photos from Mary Beth

On a Mac she may say "use the photos in my Downloads". Copy each one into `site/images/` with a
lowercase hyphenated name, resize it (see Content rules), and confirm with her who or what is in it
before writing alt text if you cannot tell.

In a browser session you may not be able to save a photo she attaches as a file. Check whether the
file actually exists in the repository before using it. If it does not, do not guess or substitute
another image: tell her to email the photo to Eric, and carry on with the rest of the change.

## Mary Beth's style rules (always follow)

- Plain, natural wording. Sentence case for every heading and button. No all-caps labels, no tag
  pills, no decorative arrows.
- The look is "snapshots": photos are shown as prints (paper border, soft shadow, a clear tilt of 2 degrees or more; text cards and boxes stay straight, except the pinned What's new notes, which tilt 1.5 degrees like a bulletin board) on a
  faint paper texture. Tape and pins are used sparingly: taped prints and pinned "What's new" notes on
  the home page, the pinned notes on Updates, and little tape anywhere else (a matching pair, like the two cards on the Apply page,
  is fine; tape on one item of a pair and not the other is not).
- No "eyebrows" (small labels or kickers above a heading) and nothing else that reads as a template or
  AI-generated look. Put that information in the text or a facts line instead.
- Never describe farms as "real" (not "real farms"). Use "working farms" or just "farms".
- Avoid claims that could expose REA to legal risk. If unsure, ask Mary Beth; she checks with
  Inquiring Systems.
- Print materials use white backgrounds.
- Colors and fonts come from the CSS variables at the top of `site/styles.css` (`--green`, `--gold`, `--rust`,
  `--paper`, `--ink`; Lora for headings, Source Sans 3 for text). Do not introduce new colors or fonts.

## Content rules

- **Photos:** only add photos Mary Beth supplies. She confirms everyone pictured has signed a media
  waiver. Resize before adding (longest side about 1600px, under about 250 KB; on a Mac:
  `sips -Z 1600 file.jpg`), use a lowercase hyphenated file name, and write alt text that describes
  what is in the photo.
- **Application form:** one Google Form link is used in 4 places (home, programs and apply pages).
  If it changes, replace every copy.
- **Donations** go through Zeffy forms; links are listed in `docs/REFERENCE.md`.
- **Outside links** open in a new tab and carry the screen reader note `(opens in a new tab)`, like the
  existing ones.
- **Accessibility:** one h1 per page, alt text on every image, keep the skip link and visible focus.
- The Sonoma County Agriculture Workplan Tracker (`https://lumadata.org/ag`) is linked from a card on the
  home page, the "What the County is doing for agriculture" section on the About page, and the footer of
  every page. Mary Beth asked for it not to be in the top menu.
- Never put email addresses other than mb@regenerativeeducationalliance.org on the site without asking.

## Ask Eric first

Anything involving DNS, the domain, Cloudflare settings, GitHub settings, adding scripts or outside
services (analytics, embeds, forms), or changing how the site is structured.
