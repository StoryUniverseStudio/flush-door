# Flush door: notes for AI agents

One adjustable flat door for Blender, with solid edges and an optional kick plate. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Flush door.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Flush door.blend", link=False) as (src, dst):
    dst.objects = ["Flush door"]
door = dst.objects[0]
bpy.context.scene.collection.objects.link(door)

modifier = door.modifiers["Flush door"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Width"]).value = 0.813
getattr(modifier.properties.inputs, ids["Kick plate"]).value = 0.25
door.update_tag()
```

## What to rely on

- **Origin:** the bottom corner on the hinge side. The front faces -Y, and the latch is at +X, 1 m up.
- **Material slots:** `Face`, `Edge`, `Plate`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **Handles and hinges are separate.** [Lever handle](https://github.com/StoryUniverseStudio/lever-handle) fits at the height of the latch.
- **It has no hole for the handle,** because the handle covers it.

## Change it

The script is `flush-door/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render both sides and the latch edge, at all three detail levels.
