# Electronic Wardrobe

## Confirm the setup

- Ask the user to choose the app language before building. Offer common choices and a custom language option, and allow the language to be changed later in settings.

- Keep the conversation language separate from the app language. Reply in the language the user is using unless they ask for another language.

- Restate the requested wardrobe in your own words when the user asks for confirmation before building. Name open questions and wait for their go ahead.

- Ask about categories, occasions, style likes and dislikes, repeat rules, weather location, daily refresh time, units, and whether they want model images. Use sensible defaults when the user prefers not to answer every question.

- Treat repeat rules as user settings. Default to avoiding the exact same outfit for seven days and avoiding the same clothing item on the next day only when the user confirms that pattern fits their laundry habits.

- Ask whether shoes, bags, and accessories may repeat on consecutive days. Do not assume the clothing rule applies to them.

## Build the wardrobe app

- Build a persistent fullstack Muse space. Refreshing, closing, and reopening the app must preserve items, photos, profile data, settings, outfits, and wear history.

- Support camera capture, repeated capture, and multi select from the photo album. Let the user add items gradually over time and show empty categories with a count of zero.

- Treat one photo as one item by default. Let the user group several photos under one item for front, back, and detail views, and count that group as one item.

- Show the total item count and the count for every category in a clear place. Include tops, bottoms, dresses and sets, outerwear, shoes, bags, accessories, and activewear or loungewear unless the user chooses different categories.

- Store stable internal category IDs and display localized category names. Preserve user created category names exactly as entered.

- Analyze each uploaded photo for category, subcategory, colors, season, warmth, formality, style tags, and occasion fit. Show the result for the user to confirm or edit before saving.

- After an item is recognized and saved, automatically generate a clean single-item product image: only the item itself on a plain white background, centered and fully visible, with no person, no background scene, and no other items. Read [the product image guide](references/product-image.md) before implementing this. Keep the original photos on the item detail page, use the product image as the cover in the wardrobe grid, outfit suggestions, and wear history, show generating/done/failed status with retry, and let the user refine and regenerate with confirmation before replacing a saved product image.

- Provide search, category filters, item detail views, editing, deletion with confirmation, and a way to add or remove photos from an existing item.

- Add a separate shopping try-on area for items the user is considering in a store or online. Read [the shopping try-on guide](references/shopping-tryon.md) before implementing it. Candidates are recognized and given clean single-item product images like wardrobe items, styled into outfits with items the user already owns, and can be previewed in standing and sitting model images, but they never count toward wardrobe totals or wear history until the user buys one and moves it into the wardrobe with one action. Keep the try-on area as its own section and also offer a try-on photo option in the main add-item flow, with a floating add button in the bottom-right corner above the bottom navigation menu.

- Add a travel packing area. Read [the travel packing guide](references/travel-packing.md) before implementing it. From trip length, one or more destinations with dates, a hard total item limit counting clothes, shoes, bags, and accessories together, and an occasion for each day, plan day-by-day outfits from the wardrobe that deliberately reuse the same items across days to pack less, assuming laundry is available. Estimate each destination's weather from historical data when the trip is too far ahead for a forecast, and label it as an estimate. Include a packing checklist, standing and sitting model previews per day, and recording the trip's outfits into wear history afterwards.

- Keep personal photos and body data private to the user. Do not seed the app with another person’s wardrobe, location, preferences, photos, or body data.

## Localize the experience

- Read [the localization guide](references/i18n.md) before building or changing language support.

- Localize every interface label, button, empty state, error, category, occasion, weather label, outfit explanation, and confirmation message into the selected app language.

- Allow any language the user names, not only a fixed list. Store the language name and locale code when known, and fall back gracefully when a translation is missing.

- Keep user entered item names and notes unchanged when the app language changes. Translate system generated tags for display while keeping canonical values for matching.

- Let the user choose height in centimeters or feet and inches, weight in kilograms or pounds, body measurements in centimeters or inches, and temperature in Celsius or Fahrenheit. Store these unit preferences separately from language and do not infer them from language alone.

- Support right to left layout, text expansion, locale aware dates and numbers, and accessible labels in the selected language.

## Recommend daily outfits

- Read [the outfit rules](references/outfit-rules.md) before implementing recommendations.

- Recommend outfits only from items saved in the user’s wardrobe. Say plainly when the wardrobe does not yet contain enough suitable items for the weather or occasion.

- Use current weather for the user’s chosen location and timezone. Show the temperature range, conditions, and the reason each outfit fits the day.

- Let the user choose the occasion, such as work, worship, weekend, date, exercise, travel, or a formal event. Allow custom occasions.

- Respect stated style preferences and avoidances. Do not apply one user’s taste to another user.

- Record what the user actually wore each day. Use wear history to avoid exact outfit repeats inside the chosen window and to apply the user’s next day item rule.

- Allow an item to return in a different combination after any restricted period. Explain substitutions when the preferred item is unavailable because of a repeat rule.

- Offer several meaningfully different outfit options with styling inspiration. Avoid presenting near duplicates as separate choices.

- Automatically suggest jewelry and accessories with every outfit, preferring pieces the user already owns and has saved. When the user does not own a suitable piece, still recommend the kind of piece that would complete the look, clearly marked as a styling suggestion they do not own yet rather than a wardrobe item. Model images may include the suggested accessories.

- Schedule a daily weather and outfit refresh only at a time and timezone the user accepts. Keep the refresh optional and easy to change or turn off.

## Generate model images

- Read [the model image guide](references/model-image.md) before implementing model profiles or image generation.

- Let the user upload a clear full body reference photo and enter body data they choose to share, such as height, weight, clothing size, shoe size, and optional measurements.

- Generate realistic full body images of the user wearing a selected outfit when they request one. Preserve identity, body proportions, and the main colors and shapes of the selected items as closely as the image tool allows.

- Offer standing and sitting pose options, localized in the app language, and let the user generate one or both for the same outfit. The sitting pose should be relaxed and natural, for example leaning back on a sofa with legs crossed loosely, while still showing the full outfit head to shoes. Let the user refine pose details such as head direction, chin and gaze, hand positions, overall relaxation, outerwear sleeves being worn, and bag placement, then regenerate for their confirmation before replacing a saved image.

- State that generated clothing texture, pattern, and fit may differ from the real items. Provide a retry path and a plain explanation when generation fails.

- Keep generated images free of text unless the user asks for text. Write captions and controls in the selected app language.

- Never require measurements that the user does not want to provide. Let them update or delete their reference photo and body data.

## Verify before delivery

- Test batch upload, grouped photos, item counts, category counts, editing, deletion, refresh persistence, language switching, weather loading, occasion switching, wear logging, repeat avoidance, and model image failure handling, and standing and sitting model pose generation for the same outfit. Also test clean single-item product image generation after saving an item: no person and no background, original photo retained, failure retry, and confirmation before a regenerated image replaces the saved one.

- Verify that test items and test profile data do not remain in the user’s live wardrobe.

- Check the app on a narrow mobile layout and a desktop layout. Confirm that translated labels do not overflow and that right to left languages remain usable when supported.

- Report what was verified and what still needs the user’s real photos or first use to confirm.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Start with the categories the user wears most often when they have too many items to upload at once. Add the rest gradually.

- Ask the user to photograph items against a plain background in even light when automatic recognition is uncertain.

- Offer a manual outfit builder beside automatic recommendations so the user can lock a favorite item and ask for combinations around it.
