# Final Fantasy Card CSVs: Every Set Released in CSV Format

Clean, auto-updated CSV checklists for every Final Fantasy TCG set (**36 sets**, **5,425 cards**).

**Browse the full [Final Fantasy Card Database](https://finalfantasy.tradingcarddex.com/database)** with high-res card art, 3D card viewer, set statistics, and filters, completely free.

Maintained by **[Trading Card Dex](https://tradingcarddex.com)**: Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games.

---

## What's Inside

This repository contains CSV files for every Final Fantasy TCG set. Each set CSV includes four columns:

| Field | Description |
|---|---|
| `Name` | Card name |
| `Number` | Collector / serial number within the set |
| `Rarity` | Official card rarity |
| `URL` | Direct link to the card page on [Trading Card Dex](https://finalfantasy.tradingcarddex.com/database) (images, text, variants & market prices) |

Updated automatically every week when new sets release.

---

## Quick Start

### Download a Single Set

```bash
curl -O "https://raw.githubusercontent.com/tradingcarddex/Final-Fantasy-Card-CSV/main/sets/FFTCG-Opus-I.csv"
```

### Use in Google Sheets (No Coding Required)

Paste this formula into any cell to import a set directly into your spreadsheet:

```
=IMPORTDATA("https://raw.githubusercontent.com/tradingcarddex/Final-Fantasy-Card-CSV/main/sets/FFTCG-Opus-I.csv")
```

### Use in Python

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/tradingcarddex/Final-Fantasy-Card-CSV/main/sets/FFTCG-Opus-I.csv")
print(df.head())
```

### Use in JavaScript

```javascript
const response = await fetch("https://raw.githubusercontent.com/tradingcarddex/Final-Fantasy-Card-CSV/main/sets/FFTCG-Opus-I.csv");
const csv = await response.text();
```

---

## Who Uses This

- **Collectors** building personal checklists and tracking their collections
- **Content creators** referencing card data for articles, videos, and guides
- **Data enthusiasts** analyzing rarity distributions and set compositions

---

## About Trading Card Dex

Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games. The [Final Fantasy Card Database](https://finalfantasy.tradingcarddex.com/database) covers every Final Fantasy TCG set with high-res card art, 3D card viewer, rarity, market prices, and full-text search. Track live TCG prices and historical price charts on [Cardlytics](https://cardlytics.app).

### Connect

- 🌐 [Trading Card Dex](https://tradingcarddex.com)
- 🎴 [Final Fantasy Card Database](https://finalfantasy.tradingcarddex.com/database)
- 📈 [Cardlytics (TCG Prices & History)](https://cardlytics.app)
- 📌 [Pinterest](https://www.pinterest.com/tradingcarddex/)
- 𝕏 [Twitter / X](https://x.com/tradingcard_dex)
- 📘 [Facebook](https://www.facebook.com/tradingcarddex)
- ⚙️ [GitHub](https://github.com/tradingcarddex)
- ▶️ [YouTube](https://www.youtube.com/@tradingcarddex)
- 🔍 [Google](https://share.google/29KhJqD7Ubp6fCCMZ)
- 📄 [Scribd](https://www.scribd.com/user/949762294/Trading-Card-Dex)
- 🔖 [Substack](https://tradingcarddex.substack.com/)

---

# Final Fantasy Card CSV Index

**Total: 36 sets (5,425 cards)**

## Sets

| Set Name | Cards | CSV File |
|---|---:|---|
| [Beyond Destiny](https://finalfantasy.tradingcarddex.com/sets/beyond-destiny-card-list) | 163 | [`sets/FFTCG-Beyond-Destiny.csv`](sets/FFTCG-Beyond-Destiny.csv) |
| [Blissful Eternity](https://finalfantasy.tradingcarddex.com/sets/blissful-eternity-card-list) | 166 | [`sets/FFTCG-Blissful-Eternity.csv`](sets/FFTCG-Blissful-Eternity.csv) |
| [Boss Deck: Chaos](https://finalfantasy.tradingcarddex.com/sets/boss-deck-chaos-card-list) | 28 | [`sets/FFTCG-Boss-Deck-Chaos.csv`](sets/FFTCG-Boss-Deck-Chaos.csv) |
| [Boss Deck: Final Fantasy VII](https://finalfantasy.tradingcarddex.com/sets/boss-deck-final-fantasy-vii-card-list) | 29 | [`sets/FFTCG-Boss-Deck-Final-Fantasy-VII.csv`](sets/FFTCG-Boss-Deck-Final-Fantasy-VII.csv) |
| [Crystal Dominion](https://finalfantasy.tradingcarddex.com/sets/crystal-dominion-card-list) | 171 | [`sets/FFTCG-Crystal-Dominion.csv`](sets/FFTCG-Crystal-Dominion.csv) |
| [Dawn of Heroes](https://finalfantasy.tradingcarddex.com/sets/dawn-of-heroes-card-list) | 158 | [`sets/FFTCG-Dawn-of-Heroes.csv`](sets/FFTCG-Dawn-of-Heroes.csv) |
| [Deck exclusive cards](https://finalfantasy.tradingcarddex.com/sets/deck-exclusive-cards-card-list) | 104 | [`sets/FFTCG-Deck-exclusive-cards.csv`](sets/FFTCG-Deck-exclusive-cards.csv) |
| [Dreamlike Oceans](https://finalfantasy.tradingcarddex.com/sets/dreamlike-oceans-card-list) | 164 | [`sets/FFTCG-Dreamlike-Oceans.csv`](sets/FFTCG-Dreamlike-Oceans.csv) |
| [Emissaries of Light](https://finalfantasy.tradingcarddex.com/sets/emissaries-of-light-card-list) | 170 | [`sets/FFTCG-Emissaries-of-Light.csv`](sets/FFTCG-Emissaries-of-Light.csv) |
| [FF: Promo Cards](https://finalfantasy.tradingcarddex.com/sets/ff-promo-cards-card-list) | 190 | [`sets/FFTCG-FF-Promo-Cards.csv`](sets/FFTCG-FF-Promo-Cards.csv) |
| [From Nightmares](https://finalfantasy.tradingcarddex.com/sets/from-nightmares-card-list) | 168 | [`sets/FFTCG-From-Nightmares.csv`](sets/FFTCG-From-Nightmares.csv) |
| [Gunslinger in the abyss](https://finalfantasy.tradingcarddex.com/sets/gunslinger-in-the-abyss-card-list) | 171 | [`sets/FFTCG-Gunslinger-in-the-abyss.csv`](sets/FFTCG-Gunslinger-in-the-abyss.csv) |
| [Hidden Hope](https://finalfantasy.tradingcarddex.com/sets/hidden-hope-card-list) | 157 | [`sets/FFTCG-Hidden-Hope.csv`](sets/FFTCG-Hidden-Hope.csv) |
| [Hidden Legends](https://finalfantasy.tradingcarddex.com/sets/hidden-legends-card-list) | 161 | [`sets/FFTCG-Hidden-Legends.csv`](sets/FFTCG-Hidden-Legends.csv) |
| [Hidden Trials](https://finalfantasy.tradingcarddex.com/sets/hidden-trials-card-list) | 164 | [`sets/FFTCG-Hidden-Trials.csv`](sets/FFTCG-Hidden-Trials.csv) |
| [Journey of discovery](https://finalfantasy.tradingcarddex.com/sets/journey-of-discovery-card-list) | 164 | [`sets/FFTCG-Journey-of-discovery.csv`](sets/FFTCG-Journey-of-discovery.csv) |
| [Legacy Collection](https://finalfantasy.tradingcarddex.com/sets/legacy-collection-card-list) | 402 | [`sets/FFTCG-Legacy-Collection.csv`](sets/FFTCG-Legacy-Collection.csv) |
| [Opus I](https://finalfantasy.tradingcarddex.com/sets/opus-i-card-list) | 217 | [`sets/FFTCG-Opus-I.csv`](sets/FFTCG-Opus-I.csv) |
| [Opus II](https://finalfantasy.tradingcarddex.com/sets/opus-ii-card-list) | 148 | [`sets/FFTCG-Opus-II.csv`](sets/FFTCG-Opus-II.csv) |
| [Opus III](https://finalfantasy.tradingcarddex.com/sets/opus-iii-card-list) | 154 | [`sets/FFTCG-Opus-III.csv`](sets/FFTCG-Opus-III.csv) |
| [Opus IV](https://finalfantasy.tradingcarddex.com/sets/opus-iv-card-list) | 149 | [`sets/FFTCG-Opus-IV.csv`](sets/FFTCG-Opus-IV.csv) |
| [Opus IX](https://finalfantasy.tradingcarddex.com/sets/opus-ix-card-list) | 141 | [`sets/FFTCG-Opus-IX.csv`](sets/FFTCG-Opus-IX.csv) |
| [Opus V](https://finalfantasy.tradingcarddex.com/sets/opus-v-card-list) | 167 | [`sets/FFTCG-Opus-V.csv`](sets/FFTCG-Opus-V.csv) |
| [Opus VI](https://finalfantasy.tradingcarddex.com/sets/opus-vi-card-list) | 131 | [`sets/FFTCG-Opus-VI.csv`](sets/FFTCG-Opus-VI.csv) |
| [Opus VII](https://finalfantasy.tradingcarddex.com/sets/opus-vii-card-list) | 139 | [`sets/FFTCG-Opus-VII.csv`](sets/FFTCG-Opus-VII.csv) |
| [Opus VIII](https://finalfantasy.tradingcarddex.com/sets/opus-viii-card-list) | 149 | [`sets/FFTCG-Opus-VIII.csv`](sets/FFTCG-Opus-VIII.csv) |
| [Opus X](https://finalfantasy.tradingcarddex.com/sets/opus-x-card-list) | 162 | [`sets/FFTCG-Opus-X.csv`](sets/FFTCG-Opus-X.csv) |
| [Opus XI](https://finalfantasy.tradingcarddex.com/sets/opus-xi-card-list) | 164 | [`sets/FFTCG-Opus-XI.csv`](sets/FFTCG-Opus-XI.csv) |
| [Opus XII](https://finalfantasy.tradingcarddex.com/sets/opus-xii-card-list) | 151 | [`sets/FFTCG-Opus-XII.csv`](sets/FFTCG-Opus-XII.csv) |
| [Opus XIII: Crystal Radiance](https://finalfantasy.tradingcarddex.com/sets/opus-xiii-crystal-radiance-card-list) | 167 | [`sets/FFTCG-Opus-XIII-Crystal-Radiance.csv`](sets/FFTCG-Opus-XIII-Crystal-Radiance.csv) |
| [Opus XIV: Crystal Abyss](https://finalfantasy.tradingcarddex.com/sets/opus-xiv-crystal-abyss-card-list) | 153 | [`sets/FFTCG-Opus-XIV-Crystal-Abyss.csv`](sets/FFTCG-Opus-XIV-Crystal-Abyss.csv) |
| [Rebellion's Call](https://finalfantasy.tradingcarddex.com/sets/rebellion-s-call-card-list) | 166 | [`sets/FFTCG-Rebellions-Call.csv`](sets/FFTCG-Rebellions-Call.csv) |
| [Resurgence of Power](https://finalfantasy.tradingcarddex.com/sets/resurgence-of-power-card-list) | 173 | [`sets/FFTCG-Resurgence-of-Power.csv`](sets/FFTCG-Resurgence-of-Power.csv) |
| [Starter Set 2025](https://finalfantasy.tradingcarddex.com/sets/starter-set-2025-card-list) | 10 | [`sets/FFTCG-Starter-Set-2025.csv`](sets/FFTCG-Starter-Set-2025.csv) |
| [Starter Set: Heavensward](https://finalfantasy.tradingcarddex.com/sets/starter-set-heavensward-card-list) | 8 | [`sets/FFTCG-Starter-Set-Heavensward.csv`](sets/FFTCG-Starter-Set-Heavensward.csv) |
| [Tears of the Planet](https://finalfantasy.tradingcarddex.com/sets/tears-of-the-planet-card-list) | 146 | [`sets/FFTCG-Tears-of-the-Planet.csv`](sets/FFTCG-Tears-of-the-Planet.csv) |

---

## License

Licensed under **[CC BY 4.0](LICENSE)** (Creative Commons Attribution 4.0 International).
Free to use in spreadsheets, apps, videos, and commercial projects with attribution to **[Trading Card Dex](https://tradingcarddex.com)**.
