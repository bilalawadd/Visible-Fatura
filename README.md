# Visible Fatura — Offline PWA

A small invoice generator that runs in the browser on phone, tablet, and computer.

## Included
- Fully responsive HTML/CSS/JavaScript interface
- Works offline after installation as a PWA
- Automatic totals
- Multiple products
- Invoice history stored locally on the device
- High-resolution PNG generation
- Mobile Share Sheet support
- Save-to-gallery workflow (Share Sheet on iPhone; download/share on Android)
- Native one-page PDF export generated offline
- Print support
- Automatic invoice numbering
- No external JavaScript libraries and no server/database required for normal use

## Important: phone installation
A PWA must be opened from HTTPS once before the browser can install/cache it. Put this folder on any static HTTPS host (GitHub Pages, Netlify, Cloudflare Pages, your own HTTPS site, etc.). After opening it once:

### iPhone / iPad
Safari → Share → **Add to Home Screen**.
For an invoice image, tap **Salvar na Galeria** and choose **Save Image / Salvar Imagem** in the iOS share sheet.

### Android
Chrome → menu → **Install app / Add to Home screen**.
The app then works offline. The gallery button uses the phone sharing interface when supported, otherwise it downloads the PNG.

## Desktop/local testing
You can test the form by opening `index.html` directly. Service workers/installability require HTTP/HTTPS.
For a local server, from this folder run:

```bash
python -m http.server 8080
```

Then open http://localhost:8080

## Data
Invoices and the next invoice number are stored in browser localStorage on that device. Clearing browser/site storage deletes that history.
