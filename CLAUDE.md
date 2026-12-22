# Teton Tutors website — house rules

This repository is the public website for Teton Tutors, tetontutors.org.
Staff edit it by asking Claude. Read this whole file before changing anything.

## How the site works

- It is a Jekyll site. GitHub Pages builds and publishes it a minute or two after a change is pushed to `main`.
- `_config.yml` holds the email, phone, address, and the Apply links. Change them there, never inside a page.
- `_data/nav.yml` is the main menu.
- `_includes/header.html` and `_includes/footer.html` appear on every page.
- Each page is one `.html` file in the top folder. The file name is the page's address.

## Tutors

- Each tutor has one file in `_tutors/`, named with their first name in lowercase (`monica.html` is `/monica`).
- The top of the file holds `name`, `photo`, `listed`, `order`, and `description`. The bio goes below the second `---`.
- Meet Our Tutors builds itself from these files. `listed: false` hides a tutor from the grid but keeps their page. `order` sets their place in the grid.
- To add a tutor, copy an existing tutor file, rename it, and change everything in it.
- The RadAcad website links to these bio pages, so never rename a tutor file.

## Rules

1. Never rename a page file or change a `permalink`.
2. Every page needs a `title` and a `description` under 160 characters.
3. Links between pages start with `{{ site.baseurl }}/`.
4. Every image needs `alt` text.
5. Change only what was asked.
6. Club and class sign-ups go through LogPose: `https://app.logpose.live/enroll/teton-tutors`.

## Google and old addresses

- `redirects/` holds one small file for each old address that Google or parents may still use. Each one sends people to the right page. If a page ever has to move, add a file there for its old address. Don't delete these.
- The words in the browser tab and in Google's blue link come from `title`. A few pages also have `seo_title`, which is the longer title Google already knows from the old site. Don't change a `seo_title` without asking Garrett.
- `sitemap.xml` and `robots.txt` build themselves. New pages are added automatically.
- While `baseurl` is set, every page tells Google to skip it, because this is only the preview. At launch, `baseurl` becomes `""` and that turns off by itself. Check that no page says `noindex` after launch.

## Voice

The site should sound like Garrett wrote it. A parent should believe he did.

- Use short sentences, short paragraphs, and plain language.
- Use complete sentences with correct grammar. Never use sentence fragments.
- Don't use corporate words (leverage, synergize, facilitate, stakeholders) or hype (amazing, incredible, life-changing, transformative).

## Brand

- Colors: yellow `#f9d475`, navy `#29334c`, near-black `#222`.
- Fonts: Kreon for headings and Mulish for body text.
