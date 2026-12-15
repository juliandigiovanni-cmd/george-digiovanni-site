# Image credits

## george-portrait.jpg
George di Giovanni, studio portrait. Sent by George via OneDrive on 2026-09-16 for use
on the site. The homepage hero. Original `16sept26/34-2.jpg` in the parent Dropbox
folder, 900×1200 — already 3:4, so it is used uncropped, resized to 720×960 and
re-encoded.

It replaced `george.jpg`, a 2003 family photograph at 480×640 (original
`George.2003.jpg`; the copy the site used is in `16sept26/superseded/`).

This is the only photograph of George on the site. Three others were removed in the
same pass: public-domain portraits of Kant (Wikimedia, artist unknown) and Hegel
(Wikimedia, Schlesinger 1831), which flanked him in the old triptych hero, and
`george-81.jpg`, a family photograph that floated beside the CV heading. Wikimedia
still has the paintings; the original of the third is `George at 81.JPG` in the parent
Dropbox folder.

## video-poster-2020.jpg
A frame 15 seconds into George's own 2020 video (`DI.GIOVANNI.hEGEL.bERLIN2020.mov` in
the parent Dropbox folder), 1280×720. Family recording, made in his apartment by a
neighbour. The poster on `/video/`. Regenerate with `tools/poster-frame.swift`.

## Book covers

The five featured books on the homepage show their jackets. Each is publisher cover
art, used on the author's own site to represent his own book. Julian asked for them on
2026-12-14, after George had offered to send photos of the title pages once the new
book was out. If those photos arrive and George prefers them, they replace these.

| File | Book | Source | Size |
|---|---|---|---|
| `cover-religiosity-of-reason.jpg` | *The Religiosity of Reason* (Routledge, 2027), ISBN 9781041443865 | Amazon, `https://images-na.ssl-images-amazon.com/images/P/1041443862.01.LZZZZZZZ.jpg`, 2026-12-14 | 327×500 |
| `cover-hegel-challenge-of-spinoza.jpg` | *Hegel and the Challenge of Spinoza* (Cambridge, 2021), ISBN 9781108842242 | Amazon, `…/images/P/1108842240.01.LZZZZZZZ.jpg`, 2026-12-14 | 340×500 |
| `cover-science-of-logic.jpg` | *The Science of Logic* (Cambridge, 2010), ISBN 9780521832557 | Amazon, `…/images/P/0521832551.01.LZZZZZZZ.jpg`, 2026-12-14 | 340×500 |
| `cover-freedom-and-religion.jpg` | *Freedom and Religion in Kant and His Immediate Successors* (Cambridge, 2005), ISBN 9780521844512 | Open Library, `https://covers.openlibrary.org/b/id/359062-L.jpg`, 2026-09 | 331×500 |
| `cover-jacobi-main-philosophical-writings.jpg` | *Friedrich Heinrich Jacobi: The Main Philosophical Writings and the Novel Allwill* (McGill-Queen's, 1994), the 2009 paperback, ISBN 9780773536296. George asked for the paperback | Amazon, `…/images/P/0773536299.01.LZZZZZZZ.jpg`, 2026-12-15 | 333×500 |

Amazon's image server answers by ISBN-10 with no login. `LZZZZZZZ` is the largest
size it serves for these; the `._SL1000_`-style variants come back at 160 px. Amazon's
copy of the *Freedom and Religion* jacket is 314 px wide, so the Open Library copy
stays.

Look at every cover before using it. Open Library's image for the *Science of Logic*
ISBN is a scanned title page, and its sibling editions return the cover of Pinkard's
*Phenomenology of Spirit*, a different book by a different translator. The Amazon
jacket used here is the Cambridge Hegel Translations cover for di Giovanni's ISBN.

### Adding a cover

Drop the file in `src/assets/img/` and add `"cover": "<filename>"` to that book's
entry in `src/_data/books.json`. The template and CSS already handle it — the card shows the
jacket uncropped at its own proportions, with a linked caption under it.

Switch all featured books or none. A single photographed jacket beside typographic
cards reads as a broken image rather than a design choice; this was tried and
reverted. A new featured book needs its jacket before it gets `featured: true`.
