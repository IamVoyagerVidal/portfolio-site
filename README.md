# E For All — The Earth

**Interactive bilingual science lessons for Grade 5 pupils, designed by [Vidal Dias](mailto:vidal@vidaldias.com).**

A nine-week English-medium science elective (course code ค15311) taught at Chulalongkorn University Demonstration Elementary School, Bangkok. The course helps pupils build scientific English vocabulary through hands-on observation of real specimens — corals, mollusks, arthropods, rocks, and fossils.

**🌐 Live site:** [add your GitHub Pages URL here after publishing]

---

## Why this exists

Grade 5 pupils in this program are still developing their English, and most existing science materials assume fluency. I wanted lessons that:

1. **Teach vocabulary while teaching content** — every anatomy label, taxonomy level, and adjective is a word to keep.
2. **Show function alongside identity** — the popup pattern was born when a pupil asked me what the byssal notch actually *does*. "What it is" alone wasn't enough.
3. **Work reliably in a classroom** — self-contained HTML files that open in any browser, on any iPad, without login or install.
4. **Feel warm, not clinical** — Comic Sans headings, ocean palette, big touch targets. Grade 5 is Grade 5.

## What's here

| Lesson | Focal specimen | What pupils learn |
|--------|----------------|-------------------|
| **Class 3 — Bivalves** | Radiated scallop | Bivalvia taxonomy · interior + exterior shell anatomy · describing with adjectives |
| **Class 4 — Gastropods** | Cone, conch, cowrie | Gastropoda taxonomy · 15 shell morphologies (Trochiform, Convolute, Fusiform…) · deep time |
| **Class 5 — Cephalopods** | Nautilus (+ ammonite) | Cephalopoda class · chambered shell · jet propulsion · embedded 3D fossil model |

More lessons in development: Corals, Horseshoe Crab, Rocks & Minerals, Fossils (including a gem fossil), Outdoor Fieldwork, Notebook Showcase.

## Design patterns

Every lesson follows the same skeleton so pupils know what to expect:

1. Title + objectives
2. **Taxonomy** (Kingdom → Phylum → Class) — clickable rows open modals with more detail
3. Meet the specimens (comparison cards)
4. **Deep-time timeline** — when did this group appear? Go extinct?
5. **What IS a [thing]?** — four core features as clickable cards
6. **Interactive anatomy** — a diagram plus word buttons. Click a word, a popup opens showing:
   - 📖 **What it is** — the plain-English definition
   - ⚙️ **What it does** — the function
   - Both sections mirror the same content in Thai
7. Activity Time — divider slide, then a 5-step notebook activity
8. **Adjectives + sample description** — categorized vocabulary bank (Shape, Coiling, Surface, Color, Internal, Size) plus a model paragraph with color-coded highlights so pupils see how the adjectives fit together

## Technical notes

- **Single-file lessons**: each `.html` file has base64-encoded images inline, so there are no broken image references and no assets to manage. The file just works.
- **No framework**: vanilla HTML + CSS + JS. `Chart.js`, `React`, etc. are unnecessary for this kind of content and would add fragility.
- **Touch-first**: swipe navigation on tablets, big buttons (min 50px), CSS media queries down to phone widths for teacher planning on the go.
- **Bilingual by construction**: Thai text is not machine-translated at runtime — every label, popup, and description is hand-authored in both languages during lesson design.
- **Deployment**: works on Netlify, GitHub Pages, a shared drive, or a USB stick. Same file, same behavior.

## Repository structure

```
.
├── index.html                    # Landing page (this is the portfolio front door)
├── lessons/
│   ├── Class-3-Bivalves.html
│   ├── Class-4-Gastropods.html
│   └── Class-5-Cephalopods.html
├── .nojekyll                     # Tells GitHub Pages not to run Jekyll
└── README.md
```

## Deploying to GitHub Pages

1. Create a new public GitHub repo (e.g. `e-for-all-lessons`).
2. Push the contents of this `portfolio-site/` folder to `main`.
3. In the repo settings → Pages, set **Source** to `main` branch, root folder.
4. Your site will be live at `https://<your-username>.github.io/e-for-all-lessons/` within a minute or two.
5. Come back and update the "Live site" link at the top of this README.

The `.nojekyll` file is important — without it, GitHub Pages would try to process the folder with Jekyll and might mishandle underscore-prefixed files.

## Credits & attribution

Third-party media used inside lessons (all remain the property of their respective creators):

- **Cephalopod evolutionary tree** and Nautilus anatomy diagrams — adapted from the [Digital Atlas of Ancient Life](https://www.digitalatlasofancientlife.org/).
- **_Cleoniceras besairiei_ 3D model** — by [Digital Atlas of Ancient Life](https://sketchfab.com/DigitalAtlasOfAncientLife) on Sketchfab, embedded via their official iframe.
- **Nautilus underwater video** — embedded from YouTube ([source](https://youtu.be/ot7_xcdMS2k)).
- **Gastropod morphology reference plates** — screenshots from an educational video, used under fair use for classroom teaching; presenter cutout removed.
- **Anatomy line drawings** — adapted from open scientific illustrations.
- **Specimen photographs** — Vidal's personal collection.

Lesson design, HTML/CSS/JS implementation, English/Thai translations, and pedagogical framing © Vidal Dias, 2025–2026.

## Contact

**Vidal Dias** · vidal@vidaldias.com

If you teach science and want to use, adapt, or ask about the lesson pattern, please reach out. Anyone is welcome to fork this repo for their own classroom use.
