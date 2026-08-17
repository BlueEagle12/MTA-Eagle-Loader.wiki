# Physics

Eagle Loader 4.02 supports simulated custom objects and per-placement physical properties.

## Quick example

Definition defaults apply to every placement using the logical ID:

```xml
<definition
    id="movable_crate"
    dff="movable_crate"
    col="movable_crate"
    txd="props"
    simulated="true"
    physicsRoot="1218"
    mass="20"
    turnMass="30"
    airResistance="0.98"
    elasticity="0.2"
    buoyancy="50"
    centerOfMass="0,0,-0.2" />
```

A placement can override any of those values:

```xml
<object
    id="movable_crate"
    posX="100"
    posY="200"
    posZ="25"
    simulated="true"
    mass="40"
    elasticity="0.05" />
```

Placement values take precedence over definition defaults. Physical-property fields are merged individually, so changing `mass` does not discard the definition's other values.

## Simulation attributes

| Attribute | Description |
| --- | --- |
| `simulated` | Enables or disables dynamic simulation. When enabled and `frozen` is omitted, the object is unfrozen. |
| `physicsRoot` | Stock GTA:SA object model ID whose dynamic physical-properties group should be used. Valid range: `0` through `19999`. Setting it implies `simulated="true"` unless simulation is explicitly disabled. |
| `frozen` | Explicitly freezes or unfreezes the object. This overrides the automatic state selected by `simulated`. |
| `dynamic` | Placement-only shorthand. `dynamic="true"` enables simulation and prevents static-building promotion. |
| `breakable` | Controls whether the object can break. |
| `respawn` | Controls MTA object respawn behavior. |

If `physicsRoot` is omitted, Eagle Loader uses a neutral stock dynamic-object group when the custom model has no dynamic group of its own.

## Physical properties

| Attribute | MTA property | Description |
| --- | --- | --- |
| `mass` | `mass` | Linear mass. |
| `turnMass` | `turn_mass` | Rotational mass. |
| `airResistance` | `air_resistance` | Air resistance/linear damping. |
| `elasticity` | `elasticity` | Collision bounce or restitution. |
| `buoyancy` | `buoyancy` | Buoyancy response. |
| `centerOfMass` | `center_of_mass` | Three values written as `x,y,z` or `x y z`. |

`centerOfMassX`, `centerOfMassY`, and `centerOfMassZ` are also accepted, but the combined `centerOfMass` form is preferred.

## Placement-only properties

The following settings affect an individual element and are not inherited as definition physics defaults:

- `collisions`
- `doubleSided`
- `streamable`
- `alpha`
- `scale`
- `forceObject`
- `overrideFlags`

Example:

```xml
<object
    id="cloth_banner"
    posX="100"
    posY="200"
    posZ="25"
    doubleSided="true"
    collisions="false"
    alpha="220"
    scale="1.25" />
```

## Object and building behavior

MTA applies physical properties to objects, not buildings. Any placement that requests simulation, a physics root, physical values, breakability, or respawn behavior is created through the object path—even if its XML tag is `<building>`.

For clarity, use `<object>` for anything intended to move or use physics.

## Override flags

`overrideFlags` accepts comma-separated placement aliases:

```xml
<object
    id="prop"
    overrideFlags="double_sided,no_collisions,unbreakable,no_stream"
    posX="0"
    posY="0"
    posZ="10" />
```

Recommended names are:

- `double_sided`
- `no_collisions`
- `breakable` or `unbreakable`
- `frozen`
- `no_stream`

## Troubleshooting

- Use `/findid <id>` to confirm the definition, assigned model, and active elements.
- Set `streamDebug="true"` in `config.xml` to report failed property applications.
- If simulation cannot be enabled, verify that `physicsRoot` is a valid stock dynamic object.
- Do not use a building-only workflow for objects that need physics.

See [[Debugging]] for the complete diagnostic workflow.
