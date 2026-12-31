# Rug yarn: notes for AI agents

Three-colour rug yarn for Blender and Cycles. There are no models here. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Rug yarn.blend", link=True, relative=False) as (src, dst):
    dst.materials = ['Navy rug yarn', 'Red rug yarn', 'Green rug yarn', 'Natural rug yarn', 'Grey rug yarn', 'Bright rug yarn']
material = dst.materials[0]
```

## What to rely on

- **Materials:** **Navy rug yarn**, **Red rug yarn**, **Green rug yarn**, **Natural rug yarn**, **Grey rug yarn**, **Bright rug yarn**.
- **UVs:** `UVMap`, where 1 unit is 1 metre.
- **`shade`:** from 0 to 1, how much light is lost between tufts, for a rug drawn as one flat surface. It darkens dark yarn more than pale yarn, and takes away the shine.
- **`pattern`:** 0, 1 or 2, on faces or strands. Without it, everything is the first colour.
- **It works on strands and on meshes.**

## Change it

The script is `rug-yarn/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Look at it on strands, in sunlight.
