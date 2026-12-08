# Verse for Your Heart (Talata para sa Puso)

A simple static website that shows Bible verses by mood, in Tagalog or English,
with a plain-language explanation and a short prayer for each verse. Users can
save favorites.

## Features
- 9 moods, 45 verses
- Tagalog / English toggle
- Explanation and prayer for every verse
- Favorites list (saved in the visitor's own browser via localStorage)
- Listen buttons (text-to-speech) using the browser's built-in voices; Tagalog voice depends on the device
- No server, no accounts, no tracking

## Deploy
This is a single `index.html` file. Push to GitHub and import the repo in
Vercel (Framework preset: Other, no build command needed).

## Sources and licensing
- **Tagalog:** Ang Dating Biblia (1905), public domain. Later revisions
  (1915, 1933, 1978, 2001) are copyrighted by the Philippine Bible Society and
  are NOT used here. Verse wording should be checked against the 1905 text.
- **English:** King James Version. Public domain outside the United Kingdom.
  In the UK, rights are vested in the Crown (Crown's patentee: Cambridge
  University Press).
- **Explanations and prayers:** original to this project.
- **Code:** MIT License (see LICENSE).

This project is not affiliated with or endorsed by the Philippine Bible Society
or any church.

## Privacy
The app collects no personal information. Favorites are stored only in the
visitor's browser. Text-to-speech uses the browser's own voices (some browsers may use an online voice service). If you turn on Vercel Analytics or add third-party scripts,
update the privacy notice in the page.

## Disclaimer
For inspiration only. Not a substitute for professional mental health care.
