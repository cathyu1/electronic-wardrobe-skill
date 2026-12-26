# App specification

## Core screens

- Today: weather, occasion picker, outfit options, styling notes, wear button, and model image action with standing and sitting pose choices.
- Wardrobe: total count, category counts, search, filters, and item grid using clean single-item product images as covers, plus a "generate all missing product images" action when some items lack one.
- Add items: camera capture, repeated capture, album multi-select, grouped photos, recognition review, and save, plus a try-on photo option that starts a shopping candidate instead. After saving, a clean single-item product image (no person, no background) is generated automatically. A floating add button sits in the bottom-right corner above the bottom navigation menu.
- Item detail: product image with generating/done/failed status, refinement notes and regenerate with confirmation before replacing, original photos, editable tags, wear history, and delete.
- History: outfits worn by date.
- Shopping try-on: candidate items the user is considering, with recognition review, optional store/price/size/notes, outfit combinations styled with owned items, model image preview, and considering/bought/passed status. Buying moves a candidate into the wardrobe.
- Travel packing: trip days, one or more destinations with dates, a hard total item limit, an occasion per day, historical-weather estimates per destination, day-by-day outfits reusing items across days, a packing checklist, model previews, and recording the trip into wear history.
- Records: wear history by date, monthly declutter report (removable / not suiting / in-season unworn over three months, reason per item, no disposition actions), and wardrobe gap analysis (priority missing pieces with evidence and example outfits, overstocked areas).
- Item styling chat: per-item Q&A inside item detail with quick questions, free text, follow-ups, owned-item outfit proposals, save-outfit, and model images.
- Share card: vertical outfit card with layout choices and main-image selector (product collage / standing model / sitting model, in-card generation), downloadable as an image.
- Voice wear recording: speak or type one sentence, fuzzy-match wardrobe items, confirm before saving the wear log.
- Inspiration library: saved outfit photos, videos, and links with tags and favorites, element analysis, and recreate-with-owned-items; excluded from wardrobe totals.
- Profile and settings: model photo, body data, language, units, location, timezone, repeat rules, style preferences, and daily refresh.

## Data model

- `items`: id, name, category_id, subcategory, colors, seasons, warmth, formality, style_tags, occasion_tags, notes, created_at, updated_at.
- `item_photos`: id, item_id, photo reference, sort order, is_primary.
- `product_images`: id, item_id, image reference, status (`generating`, `done`, or `failed`), error, refinement notes, pending replacement image reference, created_at. One saved product image per item; a regenerated image stays pending until the user confirms replacing the saved one.
- `outfits`: id, date, occasion_id, item_ids, explanation, created_at.
- `model_images`: id, outfit_id, pose (`standing` or `sitting`), image reference, pose notes, created_at. One outfit may have both a standing and a sitting image.
- `wear_logs`: id, date, outfit_id, item_ids, notes.
- `tryon_candidates`: id, name, category_id, colors, seasons, style_tags, occasion_tags, photo references, product image reference and status, store, price, size_tried, notes, status (`considering`, `bought`, or `passed`), created_at. Candidates are excluded from wardrobe counts, recommendations, and wear history until bought.
- `profile`: reference photo, height_cm, weight_kg, clothing_size, shoe_size, shoe_size_system, measurements_cm, fit notes.
- `settings`: language name, locale, height unit, weight unit, measurement unit, temperature unit, shoe size system, location, timezone, repeat rules, style preferences, daily refresh time.
- `declutter_reports`: id, period, generated_at, flagged items with category and reason.
- `gap_reports`: id, generated_at, priority gaps with evidence and example outfit item_ids, overstocked areas.
- `item_chat_messages`: id, item_id, role, text, proposed outfit item_ids, created_at.
- `inspirations`: id, kind (`photo`, `video`, or `link`), media or URL reference, title, note, tags, favorite, analysis, created_at.
- `weather_cache`: location, date, conditions, low and high temperature in Celsius, fetched_at.

Store height in centimeters, weight in kilograms, measurements in centimeters, and temperature in Celsius internally. Convert for display according to the user's unit settings.

## Acceptance checks

- Upload several photos at once and save them as separate items.
- Group several photos under one item and confirm the count increases by one.
- Refresh and reopen the app and confirm all data remains.
- Change language and confirm system text changes while user-entered text stays unchanged.
- Change height, weight, measurement, and temperature units and confirm values convert without data loss.
- Log yesterday's outfit and confirm recommendations apply the repeat settings.
- Switch occasion and confirm recommendations change appropriately.
- Remove the model profile and confirm generated-image actions explain what is missing.
- Generate standing and sitting model images for the same outfit and confirm both are saved with localized pose labels and the same outfit items.
- Save an item from a photo that includes a person or a busy background and confirm a clean single-item product image is generated with no person and no background, becomes the wardrobe cover, and the original photo remains on the item detail page.
- Simulate a product image failure and confirm the original photo still shows with a retry action; regenerate and confirm the new image replaces the saved one only after user confirmation.
- Simulate a product image stuck generating for over ten minutes and confirm the stuck banner, per-item pause-and-regenerate, and regenerate-all appear, and that a late result from the voided attempt does not overwrite.
- Generate a declutter report and confirm out-of-season items are not flagged, every flagged item has a reason, and nothing is auto-deleted.
- Ask a per-item styling question and a follow-up, and confirm proposals use owned items.
- Create a share card and switch its main image between collage, standing, and sitting.
- Log wear by a spoken or typed sentence and confirm matches require confirmation before saving.
- Save an inspiration photo, video, and link, and confirm recreating it uses owned items and does not change wardrobe counts.
- Add a shopping try-on candidate and confirm it is styled with owned items but does not change wardrobe counts; mark it bought and confirm it becomes a real wardrobe item, and confirm a passed candidate never enters the wardrobe.
