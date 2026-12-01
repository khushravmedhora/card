# Khushrav Medhora — NFC Digital Business Card & Aerospace Engineering Portfolio

Live at: **https://khushravmedhora.github.io/card/**

A free, zero-subscription hybrid NFC digital business card and engineering portfolio built for **NTAG215** cards. Features instant one-tap **Save Contact** (`.vcf` with embedded headshot), built-in **QR Code** fallback, and a full responsive aerospace engineering portfolio below the fold.

## Files

- `index.html` — Responsive digital business card + aerospace engineering portfolio.
- `khushrav-medhora.vcf` — Standard vCard 3.0 file with embedded contact portrait, UWE Bristol affiliation, and links.
- `assets/profile.jpg` — Portrait image used in the hero cover and OpenGraph link previews.

## Updating Projects or Email

Edit the `PROFILE` and `PROJECTS` blocks near the bottom of `index.html`:

- Set `PROFILE.email` to display an Email contact row automatically.
- Update any card in `PROJECTS` with your exact project title, description, `image` path (e.g., `./assets/my-cad.jpg`), and optional `url` (PDF report, GitHub repo, or demo).
- Commit and push to `main` — GitHub Pages updates your live site and every programmed NTAG215 card automatically.
