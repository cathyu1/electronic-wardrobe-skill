# Outfit recommendation rules

## Inputs

- Saved wardrobe items with category, colors, season, warmth, formality, style tags, and occasion fit.
- Current weather and forecast for the user's chosen location and timezone.
- Selected occasion and any custom occasion.
- User style likes, dislikes, comfort needs, dress codes, and accessibility needs.
- Wear history with dates and item IDs.
- User repeat settings.

## Default categories

- Tops
- Bottoms
- Dresses and sets
- Outerwear
- Shoes
- Bags
- Accessories
- Activewear and loungewear

Let the user rename display labels, add categories, or remove unused categories. Keep internal IDs stable.

## Recommendation logic

1. Filter out items that do not fit the weather, occasion, dress code, or stated avoidances.
2. Build complete outfits from real saved items only.
3. Prefer color combinations that work together and explain the pairing in plain language.
4. Vary silhouette, color story, and formality across options.
5. Apply repeat rules before ranking the final options.
6. If no complete outfit is possible, show the closest partial outfit and name the missing category.

## Jewelry and accessory styling

- Automatically suggest jewelry and accessories with every outfit: earrings,
  necklace, bracelet, ring, watch, hair accessory, scarf, belt, or hat,
  chosen to fit the outfit's colors, neckline, formality, occasion, and
  weather.
- Prefer accessories the user already owns and has saved in the wardrobe.
  Link those suggestions to the real saved items.
- When the user does not own a suitable piece, still recommend the kind of
  piece that would complete the look, described specifically (for example
  "small gold hoop earrings" or "a thin silver chain with a pearl pendant").
  Mark these clearly as styling suggestions the user does not own yet, never
  as wardrobe items, and do not count them in item counts or wear history.
- Keep the total look balanced: suggest a few well-chosen pieces rather than
  everything at once, and explain briefly why each piece works.
- Model images may include the suggested accessories so the user can see the
  complete look, including pieces they do not own yet.

## Repeat settings

Make these configurable:

- Exact outfit repeat window in days. Default: 7.
- Avoid the same clothing item on the next day. Ask the user. This suits people who wash clothes daily.
- Whether shoes may repeat on consecutive days.
- Whether bags and accessories may repeat on consecutive days.
- Whether a favorite item may be locked into today's outfit despite a repeat rule.

An item may return in a different combination after its restricted period. If every valid outfit breaks a repeat rule because the wardrobe is still small, say so and ask whether to relax the rule for today instead of silently breaking it.

## Wear history

- Let the user mark an outfit as worn today.
- Let the user edit past wear records.
- Show recent outfits so the user can see why an item was skipped.
- Never create a laundry or unavailable status unless the user asks for one.
