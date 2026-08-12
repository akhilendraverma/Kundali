# 🕉️ Kundali Milan — Vedic Compatibility Match

A single-page **Kundali matchmaking** website. Enter the name, birth date, time, and place for two partners, and get a traditional **Ashtakoota Guna Milan** compatibility score out of 36, plus a friendly aspect-by-aspect reading (health, wealth, luck, compatibility, mental harmony, and future).

Runs entirely in the browser — no backend, no build step, no dependencies. Hosts free on GitHub Pages.

**Live site:** https://akhilendraverma.github.io/kundali/

![Style](https://img.shields.io/badge/style-festive%20Indian%20wedding-e08a00) ![Built with](https://img.shields.io/badge/built%20with-HTML%20%2B%20JS-7a1f2b) ![Backend](https://img.shields.io/badge/backend-none-2e7d32)

---

## ✨ What it does

The site calculates compatibility using the classical **Ashtakoota** ("eight kootas") system of Vedic astrology, which scores a couple out of 36 points across eight factors derived from each person's Moon **Nakshatra** (birth-star):

| Koota | Max points | What it represents |
|---|---|---|
| **Varna** | 1 | Spiritual / ego compatibility |
| **Vashya** | 2 | Mutual attraction & control |
| **Tara** | 3 | Health & destiny (birth-star) |
| **Yoni** | 4 | Physical & intimate compatibility |
| **Graha Maitri** | 5 | Mental affinity & friendship |
| **Gana** | 6 | Temperament & nature |
| **Bhakoot** | 7 | Love, wealth & family welfare |
| **Nadi** | 8 | Health & progeny |

The traditional passing threshold is **18 out of 36**. The site shows the total on an animated score gauge with a verdict, a full breakdown of all eight kootas, and six plain-language **life aspect** cards derived from those kootas.

---

## 🚀 Getting started

### Just open it
Download `index.html` and double-click to open it in any modern browser. Fill in both partners' details and press **Match Our Kundali**.

### Host it free on GitHub Pages
1. Create a repository (e.g. `kundali`) and push this folder — the main file **must** be named `index.html`.
2. Repo → **Settings** → **Pages** → **Source: Deploy from a branch** → `main` → `/ (root)` → **Save**.
3. After a minute the site is live at `https://<username>.github.io/kundali/`.

---

## 🎛️ Inputs

For each partner: **Name**, **Date of birth**, **Time of birth**, and **Place of birth**. Birth time matters because the Moon changes Nakshatra roughly every 22 hours, so an accurate time gives a more reliable birth-star.

---

## 🛠️ Built with

- **HTML5** — single self-contained file
- **CSS3** — festive maroon, gold, and rose "Indian wedding" theme (Cinzel, Poppins, and Noto Serif Devanagari fonts)
- **Vanilla JavaScript** — all Nakshatra and Ashtakoota logic, no frameworks or libraries

---

## ⚠️ Important note

Kundali Milan is a **traditional Vedic system and a part of cultural heritage — not a scientific prediction** of health, wealth, or the future. This version uses a **simplified Nakshatra calculation** for guidance and entertainment; it is not ephemeris-accurate, and the birth *place* is collected but not yet used in the math.

For an important decision, consult a qualified astrologer with a full birth-chart — and above all, trust the mutual understanding and love between the partners.

---

## 🗺️ Roadmap

- **Accurate calculation (Path A):** plug in a real astronomy engine (e.g. Swiss Ephemeris) to compute the true Moon longitude and Nakshatra from birth date, time, and place coordinates.
- **Place → coordinates:** convert the birth place to latitude/longitude and timezone so location actually feeds the calculation.
- **Shareable / printable scorecard.**

---

## 👤 Author

**Akhilendra Verma**
GitHub: [@akhilendraverma](https://github.com/akhilendraverma)

---

*Made with ♥ · Ashtakoota Guna Milan*
