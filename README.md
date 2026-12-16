# Книжкове Різдво

A single-page Christmas card. `index.html` is the whole site: open it, tap the gift, then choose a book.

Intended address: https://dmytrohh.github.io/christmas-gift/

The page sends `noindex`. There is no account, payment, or tracking on this site.

GitHub Pages is not switched on yet. The token used to push this repo cannot enable it (the Pages API returns 403, `Resource not accessible by integration`). To publish:

1. Open https://github.com/DmytroHH/christmas-gift/settings/pages while signed in as DmytroHH.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Set the branch to **main** and the folder to **/ (root)**.
4. Save.

After GitHub finishes the first build, that address serves `index.html`. To reprint the paper card, open the live page with `#print` added, then print on US Letter at 100% scale with backgrounds on and headers off. The card on that sheet is 5 by 7 inches. Its QR code should open the live page, not the bookstore.

Kindle delivery is set up separately at https://store.kebuk.com.ua/kindle.
