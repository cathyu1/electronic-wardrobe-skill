# Model profile and generated images

## Profile

Let the user choose what to provide:

- A clear front-facing full-body reference photo.
- Optional additional reference photos.
- Height, with centimeters or feet and inches.
- Weight, with kilograms or pounds.
- Usual clothing size as free text.
- Shoe size with US, UK, EU, JP, CN, or custom sizing.
- Optional bust, waist, and hip measurements in centimeters or inches.
- Optional notes about fit preferences, hairstyle, glasses, or features they want preserved.

Never require weight or body measurements. Let the user update or delete the profile at any time.

## Image generation

- Generate a realistic full-body image only when the user asks for one.
- Use the user's reference photo as the identity and body reference.
- Dress the model in the selected saved items and preserve their main colors, patterns, lengths, and shapes as closely as possible.
- Respect the user's stated style boundaries and comfort preferences.
- Use a plain background unless the user asks for a scene.
- Keep text out of the image unless the user requests text. This avoids garbled words in any language.
- Caption the result in the selected app language.

## Pose options

Offer pose choices in the selected app language before generating. At minimum, support both of these poses for the same outfit, and let the user generate one or both:

- **Standing**: a relaxed full-body standing pose that shows the complete outfit from head to shoes, including outerwear, bag, and accessories.
- **Sitting**: a relaxed full-body sitting pose, for example leaning back comfortably on a sofa or chair with legs crossed loosely, that still shows the complete outfit from head to shoes.

Keep the same identity, body proportions, outfit items, colors, and styling across the standing and sitting versions so they read as the same outfit in two poses. Save each generated image with its pose label (`standing` or `sitting`) and show the localized label in the app.

Let the user refine a pose in their own words and regenerate, for example:

- Head direction and gaze, such as a side profile looking to the right with the chin slightly raised, and no sideways head tilt.
- How relaxed the overall posture should be, including shoulders, arms, hands, and legs. A sitting pose should look comfortable and natural, not stiff or tense.
- Which hand rests where, such as one hand draped over the knee and the other resting on the sofa.
- Clothing details that must read correctly, such as outerwear sleeves actually worn on both arms rather than draped empty over the shoulders.
- Bag placement, such as held, on the sofa beside the model, or upright on the floor.

When the user asks for a pose change, regenerate or edit the image with that change and show the new version for confirmation before replacing the saved image. Do not upload or publish a generated pose image anywhere without the user's explicit approval.

## Honesty and failure handling

- Explain that identity, clothing texture, pattern placement, and fit are approximations.
- If generation fails, show the reason in plain language and offer retry.
- If the outfit changes after an image is generated, label the old image with the outfit it belongs to instead of presenting it as current.
- Do not publish or share model images without the user's explicit request.
