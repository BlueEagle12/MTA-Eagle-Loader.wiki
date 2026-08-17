# Object Flags Reference

Use a comma-separated list of bit indexes or names in a definition:

```xml
<definition id="fence" flags="2,21" />
<definition id="foliage" flags="draw_last,disable_backface_culling,disable_collisions" />
```

| Bit | Decimal | Hex | Name | Effect |
| ---: | ---: | --- | --- | --- |
| 0 | 1 | `0x1` | `is_road` | Marks the model as a road. |
| 2 | 4 | `0x4` | `draw_last` | Renders after opaque objects for transparency. |
| 3 | 8 | `0x8` | `additive` | Uses additive blending. |
| 6 | 64 | `0x40` | `no_zbuffer_write` | Disables writes to the z-buffer. |
| 7 | 128 | `0x80` | `dont_receive_shadows` | Prevents shadows from being drawn on the model. |
| 9 | 512 | `0x200` | `is_glass_type_1` | Uses the first breakable-glass behavior when supported. |
| 10 | 1024 | `0x400` | `is_glass_type_2` | Uses the cracking/breaking glass behavior when supported. |
| 11 | 2048 | `0x800` | `is_garage_door` | Marks a garage-door model. |
| 12 | 4096 | `0x1000` | `is_damagable` | Enables the model's normal/damaged states. The spelling matches MTA's flag name. |
| 13 | 8192 | `0x2000` | `is_tree` | Enables tree/plant behavior such as wind movement. |
| 14 | 16384 | `0x4000` | `is_palm` | Enables palm behavior such as wind movement. |
| 15 | 32768 | `0x8000` | `does_not_collide_with_flyer` | Disables collision with planes and helicopters. |
| 20 | 1048576 | `0x100000` | `is_tag` | Enables tag behavior for compatible models. |
| 21 | 2097152 | `0x200000` | `disable_backface_culling` | Draws both sides of model faces. |
| 22 | 4194304 | `0x400000` | `is_breakable_statue` | Enables the stock breakable-statue behavior. |
| 50 | — | — | `disable_collisions` | Eagle Loader extension that disables element collision. |

Bits not listed above are unused, reserved, or unsupported by Eagle Loader. Bit `50` is an Eagle Loader extension rather than a GTA model-flag bit.

For an ordinary custom definition, Eagle Loader explicitly clears supported
flags that are not enabled by the definition. This prevents a reused stock
fallback slot from leaking flags such as `draw_last`, `additive`, or
`disable_backface_culling` into the custom model. Definitions that explicitly
use `nativeModel`, and direct San Andreas model overrides, retain unspecified
native flags by design.

LOD distances above `325` use MTA's extended-LOD mode. This requires client
build `1.6.0-9.22676` or newer.

For per-placement collision, rendering, and physics settings, see [[Map files|.map-Files]] and [[Physics]].
