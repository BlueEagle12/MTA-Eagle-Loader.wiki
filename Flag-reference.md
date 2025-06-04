# Object Flags Reference

This page documents the object flags used for models. Each flag is represented by a bit in a 32-bit integer and can control how the model behaves or is rendered.

| Bit | Decimal | Hex | Name | Description | Examples |
|-----|---------|-----|------|-------------|----------|
| 0 | 1 | `0x1` | `is_road` | This model is a road. | Roads |
| 2 | 4 | `0x4` | `draw_last` | Model is transparent. Render this object after all opaque objects, allowing transparencies of other objects to be visible through this object. | Fences, trees |
| 3 | 8 | `0x8` | `additive` | Render with additive blending. Previous flag will be enabled automatically. | Night windows |
| 6 | 64 | `0x40` | `no_zbuffer_write` | Disable writing to z-buffer when rendering this model, allowing transparencies of other objects, shadows, and lights to be visible through this object. | Shadows, lights |
| 7 | 128 | `0x80` | `dont_receive_shadows` | Do not draw shadows on this object. | Small objects, pickups, lamps, trees |
| 9 | 512 | `0x200` | `is_glass_type_1` | Breakable glass type 1 (additional parameters defined inside the `object.dat` file, otherwise there is no effect). | Small windows |
| 10 | 1024 | `0x400` | `is_glass_type_2` | Breakable glass type 2: object first cracks on a strong collision, then it breaks (does also require `object.dat` registration). | Large windows |
| 11 | 2048 | `0x800` | `is_garage_door` | Indicates an object as a garage door (for more information see GRGE – requires `object.dat` registration). | Garage doors |
| 12 | 4096 | `0x1000` | `is_damagable` | Model with ok/dam states. | Vehicle upgrades, barriers |
| 13 | 8192 | `0x2000` | `is_tree` | Trees and some plants. These objects move on wind. | Trees, some plants |
| 14 | 16384 | `0x4000` | `is_palm` | Palms. These objects move on wind. | Palms |
| 15 | 32768 | `0x8000` | `does_not_collide_with_flyer` | Does not collide with flyer (plane or heli). | Trees, street lights, traffic lights, road signs, telegraph pole |
| 20 | 1048576 | `0x100000` | `is_tag` | This model is a tag. Object will switch from mesh 2 to mesh 1 after getting sprayed by the player. | Tags |
| 21 | 2097152 | `0x200000` | `disable_backface_culling` | Disables backface culling – as a result the texture will be drawn on both sides of the model. | Roads, houses, trees, vehicle parts |
| 22 | 4194304 | `0x400000` | `is_breakable_statue` | Objects with this model can't be used as cover, i.e., peds won't try to cover behind this object. | Statue parts in atrium |
| 50 | N/A | N/A | `disable_collisions` | Objects with this flag will have collision disabled automatically | Non collidable vegetation |
---

**Note**: Some flags (like bits 1, 4, 5, 8, 16–19) are either unused, reserved, or only applicable in specific circumstances (like animations or legacy content), and are not documented here.

Flags 50 and higher are special flags added to eagleLoader
