# General
With the fluid definitions it is possible to add your own fluids with properties. Therefor you need to add the _"fluiddefinitions"_ folder in "assets/tcutility/fluiddefinitions/".

You can add one or more json files for this. Several entries can be made in one json file or it can be structured in several files. This is up to you. The file(s) can be named as you wish.

# Layout
```json
{
    "fluidName": {
        "luminosity": "Integer",
        "density": "Integer",
        "temperature": "Integer",
        "viscosity": "Integer",
        "flowLength": "Integer",
        "canCreateSource": "Boolean",
        "effect": "String",
        "effectDuration": "Integer",
        "effectAmplifier": "Integer"
    }
}
```

* "fluidName" is the name of the fluid. Must be present and must be unique.
* "luminosity" is the luminosity of the fluid. Can be present.
* "density" is the density of the fluid. Negative density will create a gas. Can be present.
* "temperature" is the temperature of the fluid in Kelvin. Can be present.
* "viscosity" is the viscosity of the fluid. Can be present.
* "flowLength" is the length, how many blocks the fluid will flow. Have to be between 2 and 8. Can be present.
* "canCreateSource" says, that the fluid create an infinite source like Minecraft water. Can be present.
* "effect" says what effect you get, when you swim in the fluid. Can be present. Here you find a list of available [effects](https://github.com/MrTroble/TCUtility/wiki/Fluid-Effects).
* "effectDuration" is the duration of the given effect in seconds. Can be present.
* "effectAmplifier" is the effect strength of the given effect. Can be present.

# Example

```json
{
    "milk": {
        "luminosity": 0,
        "density": 1000,
        "temperature": 300,
        "viscosity": 1000,
        "flowLength": 8,
        "canCreateSource": true,
        "effect": "String",
        "effectDuration": 10,
        "effectAmplifier": 2
    }
}
```

blockstates
```json
{
  "forge_marker": 1,
  "variants": {
    "fluid": {
      "model": "forge:fluid",
      "custom": {
        "fluid": "milk"
      }
    }
  }
}
```

# Further
In addition to the registration, you must now create
* blockstates,
* block textures and
* language keys.

Which are in the standard Minecraft resource pack format.