# App specification

## Core screens

- Today: weather, occasion picker, outfit options, styling notes, wear button, and model image action with standing and sitting pose choices.
- Wardrobe: total count, category counts, search, filters, and item grid.
- Add items: camera capture, repeated capture, album multi-select, grouped photos, recognition review, and save.
- Item detail: all photos, editable tags, wear history, and delete.
- History: outfits worn by date.
- Profile and settings: model photo, body data, language, units, location, timezone, repeat rules, style preferences, and daily refresh.

## Data model

- `items`: id, name, category_id, subcategory, colors, seasons, warmth, formality, style_tags, occasion_tags, notes, created_at, updated_at.
- `item_photos`: id, item_id, photo reference, sort order, is_primary.
- `outfits`: id, date, occasion_id, item_ids, explanation, created_at.
- `model_images`: id, outfit_id, pose (`standing` or `sitting`), image reference, pose notes, created_at. One outfit may have both a standing and a sitting image.
- `wear_logs`: id, date, outfit_id, item_ids, notes.
- `profile`: reference photo, height_cm, weight_kg, clothing_size, shoe_size, shoe_size_system, measurements_cm, fit notes.
- `settings`: language name, locale, height unit, weight unit, measurement unit, temperature unit, shoe size system, location, timezone, repeat rules, style preferences, daily refresh time.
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
