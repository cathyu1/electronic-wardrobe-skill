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

## Honesty and failure handling

- Explain that identity, clothing texture, pattern placement, and fit are approximations.
- If generation fails, show the reason in plain language and offer retry.
- If the outfit changes after an image is generated, label the old image with the outfit it belongs to instead of presenting it as current.
- Do not publish or share model images without the user's explicit request.
