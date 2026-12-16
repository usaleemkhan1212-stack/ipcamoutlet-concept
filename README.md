# IpCamOutlet – homepage redesign concept

Self-contained HTML pages (all CSS and JS inline, Google Fonts only) that show how IpCamOutlet.com could look as a premium Dutch security-tech webshop. Built by TDM as a free, personalised concept for Samir.

- `index.html` – the concept homepage (Dutch, mobile-first, `noindex, nofollow`)
- `keuzehulp.html` – free tool 1: Camera-keuzehulp, a 6-question quiz that ends in a complete, compatible system with live shop prices and a WhatsApp enquiry
- `privacy-check.html` – free tool 2: Privacy-check, a short question flow (particulier / bedrijf) with a traffic-light result, a personal checklist built only from the Rijksoverheid / Ondernemersplein / Juridisch Loket rules, and a printable A5 camera sign
- Both tools are linked from the header ("Gratis tools"), the mobile menu, the footer and a "Gratis tools" section on the homepage. No data is collected or sent anywhere.
- No build step, no frameworks, nothing to install.
- Product photos from the live shop are embedded in the HTML as base64, so the page works from a single file (file://, GitHub Pages, email attachment).
- `IPCamOutlet Product Images.zip` – the original photos; not needed for publishing.
- `images/` – all full-size product photos downloaded from ipcamoutlet.com on 16 Dec 2026, renamed per model. Source material only; the page does not link to them.

The page shows the shop's catalogue and prices as listed on ipcamoutlet.com on 16 Dec 2026: Dahua IPC-HDW2441T-S, DH-IPC-HFW2441S-S, IPC-HDW3849HP-AS-PV; Hikvision DS-2CD3347G2E-LUF, DS-2CD2387G2H-LISU/SL (wit and zwart), DS-2CD2387G3-LIS2UY; Hikvision DS-7604 / 7608 / 7616 recorders; WD Purple 4TB. Added at TDM's request: Dahua NVR4104HS-P-4KS3, NVR4108HS-8P-4KS3 and DHI-NVR4216-16P-4KS3, with prices from TDM's brief (these did not appear in the shop's product sitemap on 16 Dec 2026, so confirm them with Samir). Products with a shop photo show it; the Dahua recorders and the WD Purple use a line illustration. The Dahua IPC-HFW2849S-S-IL is left out because the shop shows it with an eyeball-camera photo that does not match the bullet model.

Recorder rule (homepage builder and keuzehulp): the recorder always matches the camera brand.
- Dahua: up to 4 cameras → NVR4104HS-P-4KS3, 5–8 → NVR4108HS-8P-4KS3, more than 8 → DHI-NVR4216-16P-4KS3.
- Hikvision: up to 4 cameras → DS-7604NXI-K1/4P, 5–8 → DS-7608NXI-K2/8P, more than 8 → DS-7616NXI-K2/16P.

## What is in the page

1. Announcement bar – *Gratis verzending in heel Nederland*
2. Sticky header with wordmark, nav, search field, cart counter and mobile menu
3. Hero with a product carousel in a large circle (prev/next arrows, caption with price) and a category strip; on mobile the carousel sits directly below the buttons
4. **Stel uw camerasysteem samen** – interactive system builder (brand → number of cameras → camera type). It adds the matching PoE recorder and a WD Purple 4TB disk automatically, shows a live summary with totals incl. BTW, and opens WhatsApp with a prefilled Dutch message.
5. Shop per categorie
6. Onze populairste producten – real products and prices from the live shop, filter chips Alles / Dahua / Hikvision
7. Onze merken (Dahua: WizSense / Starlight / TiOC, Hikvision: ColorVu / AcuSense)
8. Beveilig uw woning / Beveilig uw bedrijf
9. Onze werkwijze (Advies → Bestelling → Levering → Installatie + Nazorg)
10. Waarom kiezen voor IpCamOutlet?
11. Veelgestelde vragen (accordion)
12. Contact CTA with WhatsApp and phone buttons
13. Footer (identical on all three pages) with company details, KvK, BTW, payment methods (iDEAL, Visa, Mastercard) and links to the shop's real Herroepingsrecht, Algemene voorwaarden and Privacybeleid pages
14. Slim concept bar: *Conceptontwerp voor IpCamOutlet.com, gemaakt door TDM*

## Honesty notes

- No reviews, star ratings, customer counts, stock levels, delivery times or warranty periods are shown.
- Only the products and prices listed above are used. "In winkelwagen" only updates the header counter; there is no checkout and no form collects data.
- The page carries `<meta name="robots" content="noindex, nofollow">` so it never competes with the real shop in Google.

## Publish on GitHub Pages

1. Create a new repository on GitHub, e.g. `ipcamoutlet-concept` (public, or private on a paid plan).
2. Upload `index.html`, `keuzehulp.html`, `privacy-check.html` (and this README) to the root of the repository.
   Via the web UI: *Add file → Upload files*. Or with git:

   ```bash
   git init
   git add index.html keuzehulp.html privacy-check.html README.md
   git commit -m "IpCamOutlet homepage concept and free tools"
   git branch -M main
   git remote add origin https://github.com/<your-user>/ipcamoutlet-concept.git
   git push -u origin main
   ```

3. In the repository go to **Settings → Pages**. Under *Build and deployment* choose **Source: Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
4. After a minute the page is live at `https://<your-user>.github.io/ipcamoutlet-concept/`. That is the link to send Samir. The tools are at `/keuzehulp.html` and `/privacy-check.html` under the same address.

Tip: if you later want a nicer link, add a custom domain such as `concept.thedigitalmarketing.services` under the same Pages settings.

## Local preview

Just open `index.html` in a browser. To test on your phone, run a quick local server from this folder and open your computer's IP on the phone:

```bash
python -m http.server 8080
```
