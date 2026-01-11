# General
With the item definitions it is possible to add your own items. Therefor you need to add the _"itemdefinitions"_ folder in "assets/tcutility/itemdefinitions/".

You can add one or more json files for this. Several entries can be made in one json file or it can be structured in several files. This is up to you. The file(s) can be named as you wish.

# Layout
```json
{
    "itemName": {
    }
}
```

* "itemName" is part of the name of the item. Must be present and must be unique.

# Example

```json
{
    "paper": {
    },
    "butter": {
    }
}
```

# Further
In addition to the registration, you must now create
* item model (can be included in block model),,
* item textures and
* language keys.

Which are in the standard Minecraft resource pack format.