# Outfit share card

Turn any outfit into a polished vertical card image the user can save and
post to social media.

## Card

- Portrait card, 1080x1440 (3:4), in the app's visual style, with a few
  layout choices (for example a soft color classic, a collage magazine
  style, and a minimal light style).
- Main image selector with three explicit choices: product-image collage,
  standing model image, or sitting model image. Each choice shows whether
  that image exists, is generating, or can be generated.
- If the chosen model pose does not exist yet, offer a generate button
  inside the card editor that runs the normal model-image flow; show
  progress, let the user save the collage version meanwhile, and swap the
  model image in automatically when it is ready. Regenerated model images
  still follow confirm-before-replace.
- Include outfit item thumbnails with names, and optional date, weather,
  occasion, caption, and accessories, each toggleable.
- Title and credit line are editable.
- Never put the user's location or body data on the card.

## Entry points

Offer "create share card" from the daily outfit, per-item styling chat
outfits, shopping try-on outfits, travel day outfits, and wear history.
Outfits that are not saved yet are saved first, without creating
duplicates. The finished card downloads as an image file to the user's
device.
