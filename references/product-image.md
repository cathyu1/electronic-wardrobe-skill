# Clean single-item product images

After an item is recognized and saved, generate a clean single-item product
image for it. The wardrobe should look like a tidy product catalogue, not a
pile of snapshots.

## What the product image shows

- Only the item itself. No person, no background scene, no other clothing,
  no props, and no text.
- Plain white background, item centered and fully visible, evenly lit.
- Faithful to the original photo: same colors, pattern, material look,
  details, trims, logos, and proportions. Do not redesign the item, change
  its color, or invent details that are not in the photo.
- Present the item the way a store product photo would:
  - Tops, dresses, and outerwear: front view, sleeves laid out naturally,
    outerwear sleeves actually shown as worn sleeves, not empty draped
    fabric.
  - Bottoms: front view, full length.
  - Shoes: the pair together, angled so both shoes are visible.
  - Bags: front view with handles or strap arranged neatly.
  - Accessories: laid out flat or standing as appropriate for the type.

## Flow

- Trigger generation automatically after recognition and saving. The user
  should not have to ask item by item.
- Also offer a "generate all missing" action for items saved before this
  feature existed or whose generation failed.
- Show a clear status per item: generating, done, or failed with a retry
  action. A failure must never delete or hide the original photo.
- Keep the original uploaded photos on the item detail page. Use the clean
  product image as the cover in the wardrobe grid, outfit suggestions, and
  wear history thumbnails once it exists.
- Let the user add refinement notes (for example "show the back instead" or
  "the stripes are navy, not black") and regenerate. Show the regenerated
  image for confirmation before replacing the saved product image, and let
  the user keep the old one.
- When several photos are grouped under one item, generate the product
  image from the clearest photo and keep the rest as detail views.

## Stuck generation recovery

- Generation sometimes stalls. Any item still generating after ten
  minutes is flagged as possibly stuck, with a prominent banner counting
  stuck items.
- Offer a per-item "pause and regenerate" action wherever a product image
  is generating, including try-on candidates, plus a one-tap "regenerate
  all (N items)" action that restarts every stuck generation at once
  without interrupting items that are generating normally.
- Restarting voids the stuck attempt: a late result from the old attempt
  must never overwrite the new attempt or a saved image.
- Regenerated images for items that already have a product image still
  wait for the user's confirmation before replacing it.

## Privacy

- Product images are derived from the user's own item photos and stay in the
  user's own wardrobe. Never publish or upload them without the user's
  explicit approval.
- If the source photo shows the user wearing the item, the product image
  must remove the person completely; do not keep any part of the wearer.
