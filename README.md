# JMC lecture-notes flashcards

Anki decks for first-year Imperial JMC courses, built from the lecture notes:

- **Analysis**: chapters 1–5, plus a deck on uniform convergence (from Calculus problem sheet 7)
- **Calculus and Applications**: chapters 1–23
- **Linear Algebra and Groups**: chapters 1–5

## Install

1. Download the files from the [latest release](../../releases/latest).
2. In Anki, go to Tools > Add-ons > Install from file..., choose `lecture_notes.ankiaddon` and `inline_typst.ankiaddon`, then restart Anki.
3. Double-click each `.apkg` you want (or use File > Import).

The cards work anywhere, phones included, because the maths are images. On desktop Anki the Lecture Notes add-on also makes theorem references clickable. It also adds a chapter view, a graph of how results depend on each other, and a button that opens the lecture notes at the right page. Each deck includes its course's PDF.

Inline Typst is only for editing. Click a formula in the card editor to change its Typst source, or use the Typst button to add one. It needs the [Typst CLI](https://github.com/typst/typst#installation) (`brew install typst` on a Mac). Reviewing cards works without it.

## Updating

Each new release replaces the last. Import the new `.apkg` over the old one. Anki updates the cards you already have and keeps your review history. It also replaces any edits you made to those cards, the My Notes field included, so keep anything you want to save somewhere else. If a release changes the add-on, install the new `.ankiaddon` too.
