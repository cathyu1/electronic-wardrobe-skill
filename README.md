# Electronic Wardrobe Skill for Muse

![License: MIT](https://img.shields.io/badge/License-MIT-pink.svg)
![Muse Skill](https://img.shields.io/badge/Muse-Skill-maroon.svg)
![Languages: you choose](https://img.shields.io/badge/Language-you%20choose-lightgrey.svg)

Build your own persistent electronic wardrobe with Muse. Photograph your clothes, shoes, bags, and accessories, organize them by category, and get daily outfit ideas based on the weather, the occasion, your style preferences, and what you wore recently.

Choose your own app language and your own units. Height can be centimeters or feet and inches, weight can be kilograms or pounds, body measurements can be centimeters or inches, and temperature can be Celsius or Fahrenheit.

## Preview

Illustrative mockups with fictional items and a fictional model. Your own wardrobe app is built around your clothes, language, units, location, and style preferences.

| Wardrobe overview, clean single-item product images | Daily outfit with jewelry and accessory styling |
| --- | --- |
| <img src="assets/wardrobe-overview.webp" alt="Electronic wardrobe overview with total and category counts and clean single-item product images" width="320"> | <img src="assets/daily-outfit.webp" alt="Daily outfit recommendation with jewelry and accessory suggestions" width="320"> |

| Shopping try-on | Travel packing |
| --- | --- |
| <img src="assets/shopping-tryon.webp" alt="Shopping try-on area styling a candidate item with owned wardrobe items" width="320"> | <img src="assets/travel-packing.webp" alt="Travel packing area planning day-by-day outfits across destinations within an item limit" width="320"> |

| Language and units | Model preview, standing |
| --- | --- |
| <img src="assets/language-units.webp" alt="Language and unit settings" width="320"> | <img src="assets/model-preview.webp" alt="Realistic full-body model preview wearing a recommended outfit, standing" width="320"> |

| Model preview, sitting | |
| --- | --- |
| <img src="assets/model-preview-sitting.webp" alt="Realistic full-body model preview wearing a recommended outfit, sitting" width="320"> | |

## Features

- Camera capture, repeated capture, and multi-select from your photo album
- Add a large wardrobe gradually instead of all at once
- Group front, back, and detail photos under one item without double counting
- Clear total and per-category item counts
- Automatic recognition of category, color, season, and style for you to confirm or edit
- Clean single-item product images generated automatically after saving: no person, no background, just the item on a plain white background, with your original photos kept in the item details
- Daily outfits from clothes you actually own
- Weather and occasion aware recommendations
- Automatic jewelry and accessory styling with every outfit, preferring pieces you own and suggesting pieces you do not own yet when they would complete the look
- Wear history with configurable repeat rules
- A shopping try-on area: photograph items in a store, style them with clothes you already own, preview them on your model images, and move them into your wardrobe only if you buy them
- A travel packing area: enter trip days, one or more destinations, and a total item limit, and get day-by-day outfits that reuse the same items across days to pack less, with weather estimated from historical data when the trip is far ahead, a packing checklist, and model previews
- Optional realistic full-body model images using your own reference photo and body data, in standing and relaxed sitting poses for the same outfit, with pose details you can refine
- User-selected language, including languages beyond the built-in examples
- User-selected height, weight, measurement, temperature, shoe-size, date, and time units
- Private by design: your photos and body data stay in your own Muse wardrobe

## Install

Copy this folder into your Muse custom skills directory as `electronic_wardrobe`:

```text
~/workspace/custom-skills/electronic_wardrobe/
```

The folder should contain `SKILL.md`, `skill.yaml`, and the `references` folder.

Then ask Muse:

```text
Use the electronic wardrobe skill to build my wardrobe.
```

Muse will ask about your preferred language, units, location, occasions, style preferences, and repeat rules before building your personal wardrobe app.

## Example requests

```text
Build my electronic wardrobe in Spanish. Use centimeters, kilograms, and Celsius.
```

```text
用简体中文搭建我的电子衣柜，身高用厘米，体重用公斤，温度用摄氏度。
```

```text
用繁體中文搭建我的電子衣櫃，身高用英尺英寸，體重用磅，溫度用華氏度。
```

```text
電子衣櫃を日本語で作ってください。身長はセンチメートル、体重はキログラムでお願いします。
```

More examples are in [examples/example-requests.md](examples/example-requests.md).

## Privacy

This skill contains instructions only. It does not contain anyone's clothing photos, personal photos, body data, location, or wear history. Each user builds a separate wardrobe inside their own Muse.

Only upload a model reference photo and body data if you are comfortable doing so. Weight and body measurements are optional.

## Repository contents

- `SKILL.md`: instructions Muse follows
- `skill.yaml`: skill name and description
- `references/i18n.md`: language and unit selection rules
- `references/app-spec.md`: screens, data model, and acceptance checks
- `references/outfit-rules.md`: recommendation and repeat logic
- `references/model-image.md`: model profile and image generation rules
- `references/product-image.md`: clean single-item product image rules
- `references/shopping-tryon.md`: shopping try-on area rules
- `references/travel-packing.md`: travel packing area rules
- `examples/example-requests.md`: requests in several languages
- `assets/`: illustrative preview images for this README

## License

MIT. See [LICENSE](LICENSE).

---

# Muse 电子衣柜 Skill

用 Muse 搭建属于你自己的电子衣柜。你可以拍照或从相册批量存入衣服、鞋、包和配饰，按分类查看数量，并根据天气、场合、个人风格和最近穿过什么，获得每日穿搭建议。

语言和单位都可以自己选。身高可选厘米或英尺英寸，体重可选公斤或磅，三围可选厘米或英寸，温度可选摄氏度或华氏度。

上方 Preview 是效果示意图，里面的衣服和模特都是虚构示例；你自己的电子衣柜会按你的衣服、语言、单位、所在地和风格偏好来搭建。衣服识别保存后会自动生成干净的单品图：无背景、无人物，只留单品本身在纯白底上，原始照片保留在详情页里。每套穿搭还会自动推荐首饰配饰搭配，优先用你已有的；你没有的也会推荐适合的款式，并标明是搭配建议。还有一个商场试衣区：逛街时拍下想买的衣服，先和你衣柜里已有的衣服尝试搭配、生成模特效果图，合适买下后再一键加入衣柜，不买的不会算进衣柜数量。还有一个旅游行李区：填旅行天数、一个或多个目的地和总件数上限，按历史天气推算每个地方大概的温度，规划每天穿什么，同一件单品重复搭配以减少要带的东西，鞋、包和首饰配饰一起算，带打包清单和模特图预览，旅行后记进穿着记录。模特效果图可以生成站姿和放松的坐姿，同一套衣服两种姿势都可以，头部方向、手部姿势、包包摆放等细节也可以按你的要求调整后重新生成。

安装时把本文件夹复制到 `~/workspace/custom-skills/electronic_wardrobe/`，然后对 Muse 说：“用电子衣柜 skill 帮我搭建衣柜。”

本仓库只包含 skill 说明，不包含任何人的衣服照片、本人照片、身材数据、所在地或穿着记录。
