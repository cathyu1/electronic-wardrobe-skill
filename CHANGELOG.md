# Changelog

All notable changes to the Electronic Wardrobe skill are documented here.

## v1.1.0 — 2026-12-26

- Monthly declutter report: generated on the 1st of each month and on
  demand, listing removable pieces, pieces that do not suit the user, and
  in-season pieces unworn for over three months (clock from the date the
  item was added, counting in-season time only), judged from wear records
  with a reason per item, no disposition actions, and no automatic
  deletion.
- Stuck product-image recovery: per-item "pause and regenerate" plus a
  one-tap "regenerate all" for generations stuck over ten minutes; late
  results from voided attempts never overwrite, and regenerated images
  still await confirmation.
- Per-item styling Q&A: a chat inside each item's detail page with quick
  questions, free text, and follow-ups, answering with two or three
  outfits from owned items, weather/occasion/wear-history aware, with
  save-outfit and standing/sitting model images.
- Faster generation: parallel generation instead of serial queues, result
  caching with no duplicate starts, non-blocking UI with progress, and
  outfit plans first with model images generated on demand.
- Wardrobe gap analysis: one to three priority missing pieces with
  evidence from the user's wardrobe, estimated new combinations, example
  outfits from owned items, overstocked no-buy areas, and shopping try-on
  cross-references.
- Outfit share card: vertical 1080x1440 card with layout choices and a
  main-image selector (product collage / standing model / sitting model,
  with in-card model-image generation), editable title and credit, and no
  location or body data, downloadable for posting.
- Voice wear recording: speak one sentence to log an outfit, with typing
  fallback, fuzzy matching to wardrobe items, and confirm-before-save.
- Outfit inspiration library: save liked outfit photos, videos, or links,
  with tags and favorites, AI element analysis, and recreating the look
  with owned items plus clearly labeled missing pieces.

## v1.0.0 — 2026-12-18

- First public release.
- Persistent electronic wardrobe: photo/album upload, grouped multi-photo
  items, category counts, automatic recognition for the user to confirm.
- Clean single-item product images with no person and no background.
- Daily outfits by weather and occasion with configurable repeat rules
  and wear history.
- Automatic jewelry and accessory styling, preferring owned pieces and
  labeling unowned suggestions.
- Realistic standing and sitting model images from the user's own
  reference photo, with pose refinement and confirm-before-replace.
- Shopping try-on area: style store candidates with owned items before
  buying; candidates never count toward wardrobe totals until bought.
- Floating add button above the bottom navigation with add-item and
  try-on photo options.
- Travel packing area: multiple destinations, historical-weather
  estimates, total item limit, high-reuse day-by-day outfits, packing
  checklist, model previews, and wear-history recording after the trip.
- User-selected app language (including custom languages) and
  user-selected height, weight, measurement, temperature, and shoe-size
  units, independent of each other.
