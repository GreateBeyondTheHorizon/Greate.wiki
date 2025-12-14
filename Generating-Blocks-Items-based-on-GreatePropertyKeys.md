Starting from Greate 0.0.58+, you are able to generate certain blocks and/or items via GregTech's KubeJS integration. As of version 0.0.58, this only works with tiered belts. (This will be expanded upon to work with more blocks/items in the future).

To create a custom belt in KubeJS (in a startup script):

```
const $BeltProperty = Java.loadClass("electrolyte.greate.content.gtceu.material.BeltProperty")
GTCEuStartupEvents.registry('gtceu:material', event => {
  GTMaterials.Cupronickel.setProperty(GreatePropertyKeys.BELT, new $BeltProperty([GTMaterials.Neutronium, GTMaterials.Steel], 20))
})
```
1. The array can be any length, these are the materials of the shafts the belt can support.
2. The 20 is the max length of the belt. This will be 20 by default if omitted.

You can also generate belts in Java (in a PostMaterialEvent):
```
GTMaterials.Cupronickel.setProperty(GreatePropertyKeys.BELT, new BeltProperty(List.of(GTMaterials.Neutronium, GTMaterials.Steel), 20));
```

You will have to add your own lang & textures. (Check `assets/greate/textures/block/<belt_material>/` for belt textures and `assets/greate/textures/block/<shaft_material>/axis` & `assets/greate/textures/block/<shaft_material>/axis_top` for shaft textures)