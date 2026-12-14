# ACBC Studio

The website for **acbc-studio.com**. It's plain HTML, CSS and a little JavaScript,
with no build step and nothing to install.

## Where things live

```
index.html            Home
about.html            About
work-with-me.html     Work with me
unlearning.html       Un-Learning
sensemaking.html      Sensemaking
wayfinding.html       Wayfinding
how-i-use-ai.html     How I use AI (essay)

css/
  styles.css          shared by every page: colours, fonts, header, footer, buttons
  about.css           About page only
  work.css            Work with me (the offering pages also borrow from it)
  offering.css        shared by the three offering pages
  unlearning.css      Un-Learning page
  sensemaking.css     Sensemaking page
  wayfinding.css      Wayfinding page
  essay.css           How I use AI page

js/
  script.js           menu, testimonial slider and accordions (every page)
  offering.js         forms and galleries on the offering pages

assets/
  fonts/              Aesthet Nova, Adelle Sans, Acumin Pro
  images/             shared images at the top level
    about/            About page photos
    unlearning/       Un-Learning page images
    sensemaking/      Sensemaking page images
    wayfinding/       Wayfinding page images
    work/             Work with me images
  docs/               downloadable example PDFs

_redirects            old addresses that forward to new ones (Netlify)
robots.txt            search engine rules
favicon.ico           browser tab icon
```

The pages sit at the top level because that's what gives them their clean
addresses, e.g. `about.html` is served at acbc-studio.com/about.

## Looking at it locally

Double-click any `.html` file to open it in your browser. Links in the menu such
as "/about" won't work that way, so open each page's file directly. For a closer
match to the live site, run a local server from this folder:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Editing

Each page's copy is in its `.html` file. Colours and fonts are set once at the top
of `css/styles.css`:

```
carbon #1a3031 · cotton #fef9f2 · stone #faf0e3 · beige #ede0ce
urban olive #bfc499 · forest #253c14 · peach #fccba1 · butter #fefdc9
Aesthet Nova (headings) · Adelle Sans (body) · Acumin Pro (labels)
```

Only regular weights of the fonts are licensed, so avoid bold headings.

## Spacing

Every section uses one of two spacing sizes, set once at the top of
`css/styles.css`:

| Size | Space above and below | Use it for |
|---|---|---|
| Section (`--space-section`) | 128px on laptops, down to 64px on phones | every full section: copy, cards, quotes, photo sections, closings |
| Band (`--space-band`) | 80px on laptops, down to 48px on phones | short one-line strips that sit between sections, like a pull quote or a P.S. |

A plain `section` gets the section size automatically. To make a band, add
`section--band`, e.g. `<section class="section section--band section--peach">`.
Bands in use: the About pull quote and P.S.

Don't set a section's padding by hand. If something needs more or less room,
change the token, so every page moves together. The How I use AI essay is the one
exception: its parts read as one article, so each uses the band size, and the
title sits a little closer to the opening paragraph.

## Changing styles

When you change a stylesheet, bump the `?v=` number where the page links to it
(e.g. `css/styles.css?v=48` to `?v=49`) so browsers fetch the new version.

## Publishing

Netlify publishes the `main` branch to acbc-studio.com automatically. Every push
and pull request also triggers a Netlify build, which uses up build credits, so
changes are saved locally and pushed together in batches.

Images that were no longer used anywhere on the site were moved out of this folder
in December 2026. Copies are in `~/Documents/ACBC website/unused-site-images/`.
