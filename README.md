![Bilahza](images/hero.png)

# Bilahza · بلحظة

**Find any pharmacy item near you, by typing its name or snapping a photo of the box.**

Bilahza shows which nearby pharmacy has a medicine, baby milk or skincare product in stock right now. You type a name in Arabic or English, or take a photo of the box, and the nearest pharmacies that have it come first. Pharmacies add their own page for free.

> The source code is private. It is available on request.

## Results

| What | Result |
|---|---|
| **Photo search accuracy** | 24 of 25 real-photo searches found the right product, with no wrong products shown |
| **Load test** | 300 users searching at once, across 1,500 pharmacies and 150,000 products |
| **Tests** | 95 server tests and 115 security checks, all passing |
| **Security review** | 27-point review covering logins, uploads, rate limits, CSRF, XSS and SQL injection |
| **Languages** | Full Arabic and English, right-to-left included |

## What it does

**For people looking for something**
- Search by name, in Arabic or English, with results sorted by distance
- Search by photo: snap the box and Bilahza finds the same product, in any pack size
- See only pharmacies that are open now, including night and 24-hour pharmacies
- Call the pharmacy, get directions in Google Maps, or ask on WhatsApp
- Install it on a phone's home screen like an app

**For pharmacies**
- Create a page in a few short steps: name, map pin, a live photo of the sign, products and hours
- Add a product from a photo, with an automatic clean white background
- Mark items in stock or out of stock, and set opening hours that switch the page open and closed by themselves
- Undo a deleted product or page within 30 days

**For trust**
- Every new pharmacy is checked and approved before it appears
- Verified badge and a Report button on every page

## Screenshots

| Photo search on a shelf | Photo of a medicine pack | Clean product photos |
|---|---|---|
| ![Photo search on a shelf](images/photo-search-shelf.png) | ![Photo of a medicine pack](images/photo-search-pack.png) | ![Clean product photos](images/clean-photo-tool.png) |

## How it's built

- **Photo search:** CLIP image embeddings and OCR that reads the name printed on the box, both running on the server with no paid AI service
- **Backend:** Python and SQLite, with ONNX Runtime for the models
- **Frontend:** installable web app with Leaflet and OpenStreetMap maps
- **Deployment:** Docker, ready for cloud hosting

## Status

Working product, preparing to launch with the first pharmacies in Lebanon.

---

© 2026 Sacha. All rights reserved.
