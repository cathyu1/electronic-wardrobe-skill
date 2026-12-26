# Electronic Wardrobe Skill for Muse

![License: MIT](https://img.shields.io/badge/License-MIT-pink.svg)
![Muse Skill](https://img.shields.io/badge/Muse-Skill-maroon.svg)
![Languages: you choose](https://img.shields.io/badge/Language-you%20choose-lightgrey.svg)
![Version: 1.1.0](https://img.shields.io/badge/Version-1.1.0-blue.svg)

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

| Declutter report and gap analysis | Per-item styling Q&A |
| --- | --- |
| <img src="assets/declutter-gap-report.webp" alt="Monthly declutter report and wardrobe gap analysis with reasons per item" width="320"> | <img src="assets/item-styling-chat.webp" alt="Asking how to style one item, answered with outfits from owned clothes" width="320"> |

| Outfit share card | Inspiration library |
| --- | --- |
| <img src="assets/share-card.webp" alt="Vertical outfit share card with model image and item thumbnails" width="320"> | <img src="assets/inspiration-library.webp" alt="Saved outfit inspiration photos, videos, and links" width="320"> |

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
- Monthly declutter report: what can go, what does not suit you, and what is in season but unworn for over three months, judged from wear records with a reason per item and no automatic deletion
- Wardrobe gap analysis: the few missing pieces that would unlock the most outfits, with evidence and example combinations, plus overstocked areas where buying more is not recommended
- Per-item styling Q&A: open any item and ask how to wear it, with quick questions and follow-ups answered from clothes you own
- Outfit share cards: vertical cards with layout choices and collage/standing/sitting main images, ready to post
- Voice wear recording: say one sentence to log today's outfit, confirm the matches, done
- Inspiration library: save outfit photos, videos, or links you like and recreate them with your own clothes
- Stuck-generation recovery: pause-and-regenerate per item and one-tap regenerate-all when product image generation stalls, with parallel generation and caching for speed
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
- `references/declutter.md`: monthly declutter report rules
- `references/gap-analysis.md`: wardrobe gap analysis rules
- `references/item-styling-chat.md`: per-item styling Q&A rules
- `references/share-card.md`: outfit share card rules
- `references/voice-record.md`: voice wear recording rules
- `references/inspiration.md`: outfit inspiration library rules
- `CHANGELOG.md`: version history
- `examples/example-requests.md`: requests in several languages
- `assets/`: illustrative preview images for this README

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for version history. Current version: v1.1.0 (2026-12-26).

## License

MIT. See [LICENSE](LICENSE).

---

# Muse 电子衣柜 Skill

用 Muse 搭建属于你自己的电子衣柜。你可以拍照或从相册批量存入衣服、鞋、包和配饰，按分类查看数量，并根据天气、场合、个人风格和最近穿过什么，获得每日穿搭建议。

语言和单位都可以自己选。身高可选厘米或英尺英寸，体重可选公斤或磅，三围可选厘米或英寸，温度可选摄氏度或华氏度。

上方 Preview 是效果示意图，里面的衣服和模特都是虚构示例；你自己的电子衣柜会按你的衣服、语言、单位、所在地和风格偏好来搭建。衣服识别保存后会自动生成干净的单品图：无背景、无人物，只留单品本身在纯白底上，原始照片保留在详情页里。每套穿搭还会自动推荐首饰配饰搭配，优先用你已有的；你没有的也会推荐适合的款式，并标明是搭配建议。还有一个商场试衣区：逛街时拍下想买的衣服，先和你衣柜里已有的衣服尝试搭配、生成模特效果图，合适买下后再一键加入衣柜，不买的不会算进衣柜数量。还有一个旅游行李区：填旅行天数、一个或多个目的地和总件数上限，按历史天气推算每个地方大概的温度，规划每天穿什么，同一件单品重复搭配以减少要带的东西，鞋、包和首饰配饰一起算，带打包清单和模特图预览，旅行后记进穿着记录。每月 1 号还有整理报告：根据穿着记录告诉你哪些可以不要、哪些不适合你、哪些当季超过三个月没穿（从加入衣柜算、只算当季时间），每件写明理由，不会自动删除，你自己判断后删。衣柜缺口分析会指出缺哪几件关键单品最能盘活衣柜、哪些同类同色已经太多不建议再买。点进任意一件单品可以「问搭配」，快捷问题和打字追问都可以，回答用你真实的衣服拼搭配。穿搭分享卡可以把一套穿搭做成竖版卡片发小红书/Instagram，主图可选单品拼图、站姿或坐姿模特图。语音记录说一句话就能记下今天穿了什么，确认匹配后保存。穿搭灵感区可以存你喜欢的穿搭照片、视频或链接，分析元素后用你的衣服复刻。单品图生成卡住时可以暂停并重新生成，也能一键全部重新生成。模特效果图可以生成站姿和放松的坐姿，同一套衣服两种姿势都可以，头部方向、手部姿势、包包摆放等细节也可以按你的要求调整后重新生成。

安装时把本文件夹复制到 `~/workspace/custom-skills/electronic_wardrobe/`，然后对 Muse 说：“用电子衣柜 skill 帮我搭建衣柜。”

更新日志见 [CHANGELOG.md](CHANGELOG.md)，当前版本 v1.1.0（2026-12-26）。本仓库只包含 skill 说明，不包含任何人的衣服照片、本人照片、身材数据、所在地或穿着记录。
