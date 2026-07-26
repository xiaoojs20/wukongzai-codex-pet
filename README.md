# 悟空仔 Codex Pet

悟空仔是一个给 Codex 使用的自定义桌面宠物。它是 Q 版悟空风格的武道小伙伴，平时是黑发形态，Codex 运行任务时会进入超级赛亚人形态。

Wukongzai is a chibi Goku-style Codex desktop pet. In normal movement states it keeps the black-haired form, and in the Codex `running` state it switches into a golden-haired Super Saiyan work mode.

This repository contains a complete Codex pet v2 package with standard work-state animations and 16 look-direction frames.

## Preview

Full v2 spritesheet preview:

![Goku-style Wukongzai full contact sheet](full-contact-sheet.png)

Running form preview:

![Goku-style Wukongzai running rows preview](running-rows-preview.png)

The pet uses a full v2 spritesheet. Running-related rows include:

- `running-right`: black-haired normal form, moving right
- `running-left`: black-haired normal form, moving left
- `running`: golden-haired Super Saiyan work mode, used while Codex is running a task

## Files

```text
wukongzai/
  pet.json
  spritesheet.png
  validation.json
```

Only `pet.json` and `spritesheet.png` are required for installation. `validation.json` is included as a QA record.

This repository is a complete Codex pet package. No build step is required.

## Codex Pet Format

This pet uses the Codex pet v2 format:

- `spriteVersionNumber`: `2`
- atlas size: `1536 x 2288`
- grid: `8` columns by `11` rows
- cell size: `192 x 208`
- image format: PNG with alpha transparency
- used cells must be non-empty
- unused cells must be fully transparent
- `pet.json` points to the spritesheet through `spritesheetPath`

The first nine rows are standard animation states:

| Row | State | Frames |
| --- | --- | ---: |
| 0 | `idle` | 6 |
| 1 | `running-right` | 8 |
| 2 | `running-left` | 8 |
| 3 | `waving` | 4 |
| 4 | `jumping` | 5 |
| 5 | `failed` | 8 |
| 6 | `waiting` | 6 |
| 7 | `running` | 6 |
| 8 | `review` | 6 |

Rows 9 and 10 contain the v2 look directions:

| Row | Directions |
| --- | --- |
| 9 | `000`, `022.5`, `045`, `067.5`, `090`, `112.5`, `135`, `157.5` |
| 10 | `180`, `202.5`, `225`, `247.5`, `270`, `292.5`, `315`, `337.5` |

Direction `000` means looking up. Direction `090` means looking toward screen-right, `180` means down, and `270` means screen-left.

## Installation

Clone this repository directly into your Codex pets directory:

```bash
mkdir -p ~/.codex/pets
git clone https://github.com/xiaoojs20/wukongzai-codex-pet.git ~/.codex/pets/wukongzai
```

The installed folder should contain:

```text
~/.codex/pets/wukongzai/pet.json
~/.codex/pets/wukongzai/spritesheet.png
```

Restart Codex or reload pets if the app does not pick it up immediately.

If you download the repository as a ZIP file instead, unzip it and rename the extracted folder to `wukongzai`, then place it at `~/.codex/pets/wukongzai`.

## Manifest

```json
{
  "id": "wukongzai",
  "displayName": "悟空仔",
  "description": "Q版悟空风格桌面伙伴，运行中进入超级赛亚人形态。",
  "spriteVersionNumber": 2,
  "spritesheetPath": "spritesheet.png"
}
```

## Validation

This package was checked against the Codex pet v2 atlas requirements:

- validation: passed
- dimensions: `1536 x 2288`
- rows: `11`
- columns: `8`
- transparent RGB residue: `0`
- validation errors: none
- validation warnings: none

## License

This pet is shared for personal and non-commercial use.

If you fork or remix it, please keep the pet name and source link in your README.
