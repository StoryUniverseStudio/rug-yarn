# Rug yarn

Three-colour rug yarn for Blender and Cycles.

This repository has materials only, with no models.

![Six small rugs with a border, in navy, red, green, natural, grey and bright colours](images/preview.jpg)

## Files

| File | Textures |
|---|---|
| `Rug yarn.blend` | None. It works at any distance |

## How to use it

1. Link or append the material you want:

| Material | For |
|---|---|
| **Navy rug yarn** | Navy, cream and blue |
| **Red rug yarn** | Dark red, sand and near black |
| **Green rug yarn** | Green, cream and brown |
| **Natural rug yarn** | Beige, brown and cream |
| **Grey rug yarn** | Greys |
| **Bright rug yarn** | Blue, orange and red |

2. It is made for [Rug base](https://github.com/StoryUniverseStudio/rug-base) and [Rug pile](https://github.com/StoryUniverseStudio/rug-pile). A `pattern` attribute of 0, 1 or 2 says which of the three colours goes where.

### Optional: wear and dirt

If your model has these point attributes, from 0 to 1, the material responds to them.

| Attribute | Shows |
|---|---|
| `tone` | Small differences from tuft to tuft |
| `cavity` | Dirt in the corners |
| `grime` | Dirt that is spread out |
| `shade` | Light lost between tufts, for a rug drawn as one flat surface |

**To change it,** append the material and change the settings on its **Rug yarn** node: three colours, shine and dust.

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested.

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. No images or other people's work were used. Everything is made with Blender's own noise and patterns.

The colours are by eye. The picture uses [Rug](https://github.com/StoryUniverseStudio/rug).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.0:** reads `shade`, so a flat rug seen from far away is as dark as one with real pile. Everything without `shade` looks the same as before
- **1.0.0:** first version
