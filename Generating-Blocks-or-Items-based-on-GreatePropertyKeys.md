Starting from Greate 0.0.58+, you are able to generate certain blocks and/or items via GregTech's KubeJS integration. As of version 0.0.59, this works with tiered belts, shafts, cogwheels, girders, and gearboxes.

***

### To create a custom shaft/girder/gearbox in KubeJS (in a startup script):
```
const $KineticProperty = Java.loadClass("electrolyte.greate.content.gtceu.material.KineticProperty")
GTCEuStartupEvents.registry('gtceu:material', event => {
  GTMaterials.Cupronickel.setProperty(GreatePropertyKeys.KINETIC, new $KineticProperty(3, 500))
})
```
1. The first parameter is the tier the material should use (Think GregTech tiers (ULV = 0, LV = 1, etc.))
2. The second parameter is the max capacity of the material (This should not exceed the max voltage of the first parameter)
> In the example above, since the tier is 3 (HV) the max capacity should not exceed 512.

***

### To create a custom cogwheel in KubeJS:
```
const $CogwheelProperty = Java.loadClass("electrolyte.greate.content.gtceu.material.CogwheelProperty")
GTCEuStartupEvents.registry('gtceu:material', event => {
  GTMaterials.Cupronickel.setProperty(GreatePropertyKeys.COGWHEEL, new $CogwheelProperty(GTMaterials.Aluminium))
})
```
1. The parameter should be the material used on the cogwheel itself (not the shaft part)
> Ex. For steel cogwheels, they use steel for the shaft part and andesite alloy for the cogwheel part

***

### To create a custom belt in KubeJS:
```
const $BeltProperty = Java.loadClass("electrolyte.greate.content.gtceu.material.BeltProperty")
GTCEuStartupEvents.registry('gtceu:material', event => {
  GTMaterials.Cupronickel.setProperty(GreatePropertyKeys.BELT, new $BeltProperty([GTMaterials.Neutronium, GTMaterials.Steel], 20))
})
```
1. The array can be any length, these are the materials of the shafts the belt can support. (Any material in this array **must** have a KineticProperty attached to it!)
2. The 20 is the max length of the belt. This will be 20 by default if omitted.

***

### You can also generate belts/shafts/cogwheels/girders/gearboxes in Java (in a PostMaterialEvent):
```
GTMaterials.Cupronickel.setProperty(GreatePropertyKeys.BELT, new BeltProperty(List.of(GTMaterials.Neutronium, GTMaterials.Steel), 20));
GTMaterials.Cupronickel.setProperty(GreatePropertyKeys.KINETIC, new KineticProperty(3, 500));
GTMaterials.Cupronickel.setProperty(GreatePropertyKeys.COGWHEEL, new CogwheelProperty(GTMaterials.Aluminium));
```

You will have to add your own lang & textures. (Check `assets/greate/textures/block/<material>/` for block textures & `assets/greate/textures/item/` for item textures.)