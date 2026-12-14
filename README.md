# Words App — Cloud Library & Remote Control Guide

This repository (`Himanshu-2030/words-cloud`) is the **100% free, zero-server cloud backend** for the Words app (`com.auren.words`).  
It is completely separate from your Play Store legal/landing website (`words-app`) and your private app source code (`words`).

**Just edit a JSON file here (on GitHub.com or via git push) and save—the app refreshes automatically with no rebuild needed.**

---

## 1. How to Add & Refresh Quotes

### Quickest Method (One File)
1. Open **`pack_1.json`** (or **`pack_2.json`**).
2. Scroll to the bottom of the JSON array and append new quote objects with **unique `id`s** (e.g. `"cloud_p1_016"`).
3. Commit/save to `main`.

### Quote JSON Format
```json
{
  "id": "cloud_p1_016",
  "quote": "Keep your quote under 200 characters so it fits cleanly on one screen.",
  "author": "",
  "category": "Mental toughness",
  "tags": "mental_toughness,discipline,resilience",
  "tone": "empowering",
  "intensity": 5,
  "is_premium": 0
}
```

- **`id`** *(required)*: Must be globally unique. Never reuse an ID.
- **`quote`** *(required)*: Must be **<= 200 characters**.
- **`category`** *(required)*: Match a topic name from **Topics you follow** (e.g. `"Stoicism & Ancient wisdom"`, `"Love & Relationships"`, `"Success & Ambition"`).
- **`tags`** *(required)*: Comma-separated lowercase tags used by the personalization formula.
- **`intensity`**: `1` to `5` (higher values get a small quality boost).
- **`is_premium`**: `0` = free quote, `1` = paid/monetizable quote.
- **Pack Size**: No hard limit in code; **500–1,000 quotes per pack** is recommended for fast mobile download.

### When Do Quotes Refresh on User Devices?
- **Not on every launch, not every day.**
- Only when a user's unseen local quotes drop to **`<= 40`** (`CloudSyncService`), the app checks `manifest.json`, downloads newly appended quotes (`auto_append: true`), and inserts them into SQLite without resetting seen history.

---

## 2. How to Add & Refresh Themes

1. Open **`themes.json`**.
2. Append a new theme object using a **portrait (9:16)** Unsplash or Pixabay URL (`w=1080&h=1920&fit=crop`).
3. Commit/save to `main`.

### Theme JSON Format
```json
{
  "id": "cloud_curated_041",
  "name": "Misty Pines",
  "category": "Nature",
  "background_type": "image",
  "image_url": "https://images.unsplash.com/photo-...?auto=format&fit=crop&w=1080&h=1920&q=80",
  "gradient_colors": ["#24262B", "#141416"],
  "font_style": "editorialSerif",
  "overlay_darkness": 0.42,
  "is_premium": 0
}
```

- **`category`**: Use `"Nature"`, `"Aesthetic"`, or `"Dark"` (these map directly to the filter chips on the Theme screen).
- **Default Theme**: First-time users still start on the classic `#171717` black theme (`solid_dark`).
- **When Do Themes Refresh?**: Every time a user opens the **Theme** screen, the app runs a lightweight `ETag` check on `themes.json`. If nothing changed, `0` bytes are transferred (`304 Not Modified`); if you added new themes, they appear right away.
- **Daily Freshness**: The `For you` tab automatically rotates daily and boosts the user's preferred theme category.

---

## 3. Remote Algorithm & Monetization Control (`manifest.json`)

- **Algorithm Discovery Rate**: Edit `"ranking_config": { "exploration_rate": 0.12 }` in `manifest.json` (`0.0` = pure personalization, `0.25` = more variety).
- **Monetization**: Set `"tier": "pro"` on a pack in `manifest.json` or `"is_premium": 1` on individual quotes/themes to reserve them for paid subscribers.
