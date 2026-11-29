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
- `site/index.html` holds every page. The address hash chooses the page shown (`#programs`, `#apply`,
  `#updates`, `#about`, `#wallys`, `#donate`); each page is a `data-view` block.
- `site/images/` holds every image. `site/_headers` sets caching for Cloudflare.
- `logos/` holds the REA logo files for print and social media. Not published.
- `docs/REFERENCE.md` lists open items, every outside link and every image with its alt text.

## How changes go live

Hosting is Cloudflare Pages (Eric's account), connected to this GitHub repository.

GitHub protects `main`: it only changes through a pull request, so nothing reaches the live site
without a preview first. Do all of the git work yourself; Mary Beth never runs commands.

1. **Start fresh.** `git switch main && git pull`, then `git switch -c <short-plain-name>` (for example
   `update-rooted-schedule`). Never commit to `main`.
2. Make the change, check it (below), commit with a clear message, `git push -u origin <branch>`, and
   `gh pr create` with a plain-language title and description of what visitors will see.
3. Cloudflare builds a preview for the branch at `https://<branch-name>.rea-website-404.pages.dev`
   (a minute or two; `gh pr checks` shows when it is ready). Branch names with `/` or capitals are
   shortened in the address, so keep names lowercase with hyphens. Give Mary Beth that link and say exactly
   what to look at.
4. Make any further changes she asks for on the same branch; the preview updates on each push.
5. When she says it looks right, publish with `gh pr merge --squash --delete-branch`. The live site
   updates within a couple of minutes. Then `git switch main && git pull`.
6. If something on the live site looks wrong after a merge, fix it or undo it with a new pull request
   (`git revert`), never by rewriting history.

If anything fails in a way you do not understand (a push is rejected, a merge is blocked, sign-in to
GitHub has expired), stop, tell Mary Beth in plain words that Eric needs to look at it, and do not try
workarounds.

### Photos from Mary Beth

She may say "use the photos in my Downloads" or drop files into the conversation. Copy each one into
`site/images/` with a lowercase hyphenated name, resize it (see Content rules), and confirm with her who
or what is in it before writing alt text if you cannot tell.

Before pushing, open the page in a browser and check it at phone width (375px) and desktop width,
including dark mode. Check every page you touched, not just the change.

## Mary Beth's style rules (always follow)

- Plain, natural wording. Sentence case for every heading and button. No all-caps labels, no tag
  pills, no decorative arrows.
- Never describe farms as "real" (not "real farms"). Use "working farms" or just "farms".
- Avoid claims that could expose REA to legal risk. If unsure, ask Mary Beth; she checks with
  Inquiring Systems.
- Print materials use white backgrounds.
- Colors and fonts come from the CSS variables at the top of `index.html` (`--green`, `--gold`, `--rust`,
  `--paper`, `--ink`; Lora for headings, Source Sans 3 for text). Do not introduce new colors or fonts.

## Content rules

- **Photos:** only add photos Mary Beth supplies. She confirms everyone pictured has signed a media
  waiver. Resize before adding (longest side about 1600px, under about 250 KB; on a Mac:
  `sips -Z 1600 file.jpg`), use a lowercase hyphenated file name, and write alt text that describes
  what is in the photo.
- **Application form:** one Google Form link is used in 5 places. If it changes, replace every copy.
- **Donations** go through Zeffy forms; links are listed in `docs/REFERENCE.md`.
- **Outside links** open in a new tab and carry the screen reader note `(opens in a new tab)`, like the
  existing ones.
- **Accessibility:** one h1 per page, alt text on every image, keep the skip link and visible focus.
- **Do not add the Luma Data / Sonoma County Agriculture Workplan Tracker link** until Eric and Mary
  Beth say it is ready.
- Never put email addresses other than mb@regenerativeeducationalliance.org on the site without asking.

## Ask Eric first

Anything involving DNS, the domain, Cloudflare settings, GitHub settings, adding scripts or outside
services (analytics, embeds, forms), or changing how the site is structured.
