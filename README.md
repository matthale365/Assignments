# Assignments

The weekly project assignments app, as a home-screen web app.

- **App:** https://matthale365.github.io/Assignments/
- **Data:** lives in the "Missionaries and Assignments" Google Sheet. This repo holds only the page and its icon — no names, no PIN.
- **Backend:** the sheet's Apps Script (Extensions → Apps Script in the sheet). The page talks to its web app link (`API_URL` in `index.html`).

## Using it
- **View** is open to anyone with the link.
- **Edit**, **Workers** and **Trained** need the 4-digit PIN. Set or change it in the sheet: **Assignments App → Set PIN…**
- **Trained:** tap the cap next to a name on a Regular assignment in Edit. It's stored in the sheet's *App Training* tab.
- On iPhone: open the link in Safari → Share → **Add to Home Screen**.

## Updating
`index.html` here and `Index.html` in the sheet's Apps Script are the same file. Change one, copy it to the other.

## If the app stops saving
The Apps Script web app runs as the person who deployed it. If that account is gone, open the sheet → Extensions → Apps Script →
**Deploy → New deployment → Web app**, *Execute as: Me*, *Who has access: Anyone*. Paste the new `/exec` link into `API_URL` in
`index.html` (here and in the sheet), then run **setup** once.
