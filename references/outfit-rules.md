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
