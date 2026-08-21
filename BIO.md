# BIO.md — bio.crii.me

A link-in-bio page: your profile picture, name/handle, a short bio and a list of buttons for socials, projects and contact. One page, static HTML, no build step — you edit `index.html` directly and push.

---

## How it works

Everything lives in one file: `bio/index.html`. It's plain HTML + CSS + Font Awesome icons (loaded from cdnjs). The page is dark-brutalist, matching crii.me.

Structure of the page (top to bottom):

```
profile block      → avatar, name, handle, bio text
links block        → sections (Social / Projects / Contact), each with link buttons
scripts           → (copy-to-clipboard if any, footer year…)
```

---

## Edit the basics

Open `bio/index.html` and find the `.profile` block:

```html
<div class="profile">
  <div class="avatar">
    <img src="https://crii.me/assets/pfp.png" alt="Cri">
  </div>
  <div class="name">CRI<span>.</span></div>
  <div class="handle">@crii.mp3 · crii.me</div>
  <div class="bio">
    Developer, artist and tinkerer building things at the intersection of code, creativity and chaos.
  </div>
</div>
```

- **Avatar:** change the `src` (currently points at crii.me's profile picture — you can host your own image anywhere).
- **Name / handle / bio:** edit the text directly.

## Add / edit / remove a link button

Each link is one `<a class="link-btn">` inside a section:

```html
<a class="link-btn" href="https://x.com/giocolieredev" target="_blank" rel="noopener">
  <i class="fa-brands fa-x-twitter"></i>   <!-- icon -->
  <span>Twitter / X</span>                 <!-- label -->
  <span class="link-meta">@giocolieredev</span>  <!-- small handle on the right -->
</a>
```

- **Add:** copy a block, change the `href`, icon class, label and meta. Put it under the right `<div class="section-label">` (or add a new section label).
- **Remove:** delete the block.
- **Reorder:** move the blocks.
- The first button of a section can use `class="link-btn accent"` to make it orange (like GitHub is now).

Icons are Font Awesome: `fa-brands fa-github`, `fa-brands fa-instagram`, `fa-solid fa-globe`, `fa-solid fa-envelope`, … (full list at fontawesome.com/icons).

---

## Publish changes

```bash
# in the bio repo
git add index.html
git commit -m "Update bio links"
git push
```

GitHub Pages rebuilds automatically — live at bio.crii.me in about a minute. That's it.

---

## Files

```
bio/
├── index.html     ★ everything you'll ever edit
├── CNAME          bio.crii.me
├── robots.txt     points Google at sitemap.xml
├── sitemap.js     regenerates sitemap.xml (reads CNAME)
├── sitemap.xml    auto-generated
└── README.md
```

## Setup & deploy

- Repo: `github.com/giocolieredev/bio`, GitHub Pages from `main` / root (`.nojekyll` present).
- `CNAME` = `bio.crii.me`; DNS `bio.crii.me` → `giocolieredev.github.io` (wildcard `*.crii.me` usually covers it).
- The sitemap Action (`.github/workflows/sitemap.yml`) auto-updates `sitemap.xml` on push — the same pattern as the other sub-sites.

## Gotchas

- No i18n here — if you change the bio text, it's the same for everyone.
- Keep an `alt` on the avatar image.
- If you want more than one avatar/bio style (e.g. seasonal), duplicate the `.profile` markup and swap via a small script — ask me and I'll add it.
