# Site reference

Links, images and open items for the REA website. Working rules are in `CLAUDE.md`.

## Open items

| Item | Where | What is needed |
|---|---|---|
| Instagram feed | Updates page, the four video cards (picture, title, "Watch on Instagram" link) | For now, Mary Beth picks videos and the cards link to them. A live feed (Behold, Elfsight or similar) may replace the cards later; ask Eric first. Keep the "Follow @REA_Sonoma" button. |
| Student essay | About page, "What is regenerative agriculture? Explained by a student." | Paste the student's write-up and replace `[Student name, grade, school]`. |
| New 2027 sign-up form | Every "Apply", "Join Rooted 101" and "Open the sign-up form" button | Buttons still point to the old 2026-27 form. Mary Beth will send the new link; replace every copy (see Application form below). |
| Adult payment link | Apply page, Adults column (and Programs page, Rooted 101 "Adults") | Adults pay a suggested $20 per class through a Zeffy form that is not made yet. Mary Beth will send the link. |
| Scything photos | Programs page, 2x2 grid | Mary Beth may swap in sharper pictures later. Images are `images/scything-1` to `scything-4`. Two are screenshots from video and are soft. |

## Links used on the site

| Link | Where it appears |
|---|---|
| Application form: `https://docs.google.com/forms/d/e/1FAIpQLSd1CLrE70inJYmf9Jd1HgfT0IkQ4Tnf_tJI5LchMt3x2vRIuw/viewform?usp=header` | **One application for everyone.** It appears in 4 places: the home page "Join Rooted 101" button, Rooted 101 "Apply", "Tell us your idea" under Build your own project, and "Open the sign-up form" on the Apply page. If the form address changes, replace it everywhere (find and replace). Currently a placeholder form: Mary Beth will confirm the final one. |
| Donate (general): `https://www.zeffy.com/en-US/donation-form/5f69ba49-511b-429a-8774-bf36b89f3a90` | Donate page, "Donate to REA" button (the header Donate button goes to the Donate page) |
| Wally's Snack Shack giving: `https://www.zeffy.com/en-US/donation-form/wallys-snack-shack` | Wally's page and Donate page |
| Scything giving: `https://www.zeffy.com/en-US/donation-form/petaluma-scything-partnership` | Scything card, "Help fund the program" |
| Scything events: `https://deviledeggery.org/scythe` | Scything card, "Get invited to scything events" |
| Film "From Farm to… Landfill?!": `https://www.youtube.com/watch?v=c8sZZ9QTQPg` | Zero Waste food recovery item on the Programs page, and the film item under "What's new" on the home and Updates pages |
| Instagram: `https://www.instagram.com/rea_sonoma` | Updates page and footer |
| Email: mb@regenerativeeducationalliance.org | Footer. Shown as text so it can be copied. |

All outside links open in a new tab and carry a screen reader note.

## Image table

All images are already resized for the web (about 25 to 190 KB each). Keep file names, or update every page that uses an image if you rename it.

| File | Used on | Alt text in the page |
|---|---|---|
| rea-logo.png | Header, footer, browser tab icon | REA logo |
| home-hero-group.jpg | Home hero, social preview image | REA students and mentors standing together outdoors |
| rooted-101-goat.jpg | Programs, Rooted 101 | A student smiling at a goat on a farm |
| build-your-own-project-speaker.jpg | Programs, Build your own project | A student speaking to an audience |
| scything-1-coast.jpg | Programs, scything grid | A crew member walking up a coastal meadow with a scythe, the ocean behind |
| scything-2-straw-hat.jpg | Programs, scything grid | A smiling crew member in a straw hat and plaid shirt holding a scythe |
| scything-3-chicken-barn.jpg | Programs, scything grid | A crew member in a chicken mask carrying scythes past a barn |
| scything-4-field.jpg | Programs, scything grid | A crew member scything a green field, trees behind |
| about-teens-lavender.jpg | About | Teens gathered around a mentor in a lavender garden |
| wally-memorial.jpg | Wally's page | Wally Henry, smiling in a red jacket, tied to an orange garden arbor |
| wally-build-1.jpg, wally-build-2.jpg, wally-build-3.jpg | Wally's page | Volunteers building raised beds and sharing a meal |
| wally-ben-speaking.jpg | Wally's page | Ben Henry speaking under a flower-covered arbor |
| wally-hug.jpg | Wally's page | Three people embracing beside a raised bed, seen from behind |
| wally-sign.jpg | Wally's page | The Wally's Snack Shack sign |
| video-get-to-know-rea.jpg | Updates, video card "Get to know REA" (Instagram post DROXc6mEYi8) | An REA intern smiling and holding up a strawberry in a farm field |
| video-just-having-fun.jpg | Updates, video card "Oh my lord" (Instagram post De2zIYqtO-y) | Two people dancing in front of a giant close-up of squash on the vine |
| video-what-makes-you-happy.jpg | Updates, video card "What makes you happy?" (Instagram reel DbULGYcN58E) | The words "What makes you happy?" over people working together outdoors on a sunny day |
| video-intern-profile-ruby.jpg | Updates, video card "Intern profile" (Instagram reel DVU0v0hjYTs) | Ruby, an REA intern in overalls, smiling at a picnic table, with the caption "Congrats, Ruby!" |

Every photo of a person is cleared. Mary Beth confirms that everyone pictured has signed a media waiver. Do not add photos she has not supplied.

## Design and code notes

- **Fonts:** Lora for headings, Source Sans 3 for text, loaded from Google Fonts. To host them yourself (faster, no outside request), download both and replace the Google Fonts `<link>` in every page's head.
- **Colors** are CSS variables at the top of `site/styles.css` (`--green`, `--gold`, `--rust`, `--paper`, `--ink`). A dark mode is built in and follows the visitor's device setting.
- **Style rules from Mary Beth:** plain natural wording, no all-caps labels, no tag pills, no decorative arrows. Keep new headings in sentence case.
- **Accessibility:** skip link, one h1 per page, visible focus, alt text on every image, outside links announce "(opens in a new tab)". Please run Lighthouse and a screen reader pass before launch.

